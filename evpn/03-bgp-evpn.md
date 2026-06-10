# 30 — BGP EVPN: route types, demux, mobility ext-community

`routing/bgp/src/` — BGP is the **mailroom**: it encodes/decodes EVPN NLRI (RT-1..5),
filters by route-target, runs (EVPN-aware) best-path, then hands each route type to
the right brain. It decides nothing about MACs except what the MAC-mobility
ext-community forces it to.

```
                       peers (RRs / spines)
                              │ UPDATE, AFI=l2vpn SAFI=evpn
                              ▼
            bgp_evpn_nlri_extract()          bgp_evpn.c:4856
            ── per-type extractors RT-1..RT-5 ──
                              │
                  RT import filter / RT_AF mapping
                  bgp_evpn_nlri2import_prefix()   bgp_evpn.c:2154
                              │
                  best-path (+ MAC-mobility precompare)
                  bgp_evpn_precompare_path()      bgp_evpn.c:7695
                              │
      ┌───────────────────────┼─────────────────────────┐
      ▼                       ▼                         ▼
  RT-2 → L2RIB           RT-1/RT-3 → L2RIB        RT-5 / RT-2(IP half)
  bgp_l2rib.c            RT-4 → L2FM              → IP RIB (per VRF)
  (53008)                (53018/53012/rt4 tbl)    (import-prefix conv.)

      ▲                       ▲
      │ export APIs called    │
  L2RIB local MACs        L2FM ES/EVI state
  bgp_evpn_export_rt2()   bgp_evpn_export_rt1_es/evi(), _rt3(), _rt4()
```

---

## 1. Route types & NLRI codec (`bgp_evpn.c`, `bgp_evpn.h`)

Constants `bgp_evpn.h:27-31`: `BGP_EVPN_RTYPE_EAD=1, _MAC=2, _IMET=3, _ES=4, _IP_PFX=5`.

| RT | Extractor (parse) | Internal prefix form | Prefix-form fn (export) |
|---|---|---|---|
| 1 EAD | `bgp_evpn_nlri_ead_extract()` `:4320` | `RD:[1][ESI][ETI]` | `bgp_evpn_form_rt1_ead_prefix()` `:2241` / `_evi_prefix()` `:2532` |
| 2 MAC/IP | `bgp_evpn_nlri_mac_extract()` `:4377` | `RD:[2][ETI][MLEN][MAC][PLEN][P]` | `bgp_evpn_form_rt2_prefix()` `:2973` |
| 3 IMET | `bgp_evpn_nlri_imet_extract()` `:4464` | `RD:[3][ETI][ALEN][A]` | `bgp_evpn_form_rt3_prefix()` `:3757` |
| 4 ES | `bgp_evpn_nlri_es_extract()` `:4518` | `RD:[4][ESI][ALEN][A]` | `bgp_evpn_form_rt4_prefix()` `:4028` |
| 5 IP-PFX | `bgp_evpn_nlri_ip_pfx_extract()` `:4572` | `RD:[5][ETI][PLEN][P]` | (rt5 path via `:7444`) |

Field accessors on the internal form (all `bgp_evpn.h`): rtype `:215`, EAD esi/eti
`:262`, MAC fields `:355`, IMET origin `:299`, ES fields `:412`.
ETI (Ethernet Tag) ≈ VLAN id; `bgp_evpn_get_l2_install_ids()` `bgp_evpn.h:500` maps
EVI+NI → L2RIB tableid.

---

## 2. Import demux — who gets which route

- Per-type import gate: `bgp_evpn_should_import_path()` `bgp_evpn.c:6481`
  (RT-4 never imported into tables — ES routes are signaling-only; reflected EAD
  skipped when a local export path exists `:6511`).
- RT_AF selection: `bgp_evpn_get_rt_af()` `bgp_evpn.c:27` — the L2/L3 split:

| Route | RT address-family | Lands in |
|---|---|---|
| RT-1 / RT-3 / RT-4, RT-2 MAC-only | `BGP_RT_AF_EVPN` | L2 side (L2RIB/L2FM) |
| RT-2 MAC+IPv4 / +IPv6 | `EVPN` **and** `EVPNv4`/`EVPNv6` | L2RIB **and** IP-VRF |
| RT-5 v4/v6 | `EVPNv4` / `EVPNv6` | IP-VRF only |

- L3 conversion: `bgp_evpn_ip_pfx_prefix2import_prefix()` `:2110`, dispatched from
  `bgp_evpn_nlri2import_prefix()` `:2154` (call sites `:2205-2211`).
- Per-NI adjust: `bgp_evpn_path_adjust_import()` `:6529`.

**Download to L2RIB** (`bgp_l2rib.c`):
- RT-2: receive `bgp_l2rib_recv_evpn_rt2()` `:2242` → process
  `bgp_l2rib_process_evpn_rt2()` `:1927` → publish `l2rib.client.evpn.rt2` (53008)
  with mac `:1989`, ip `:2007/:2020`, seq `:2040`, esi `:2068`.
- RT-1 → `l2rib.client.evpn.rt1` (53018); RT-3 → `l2rib.client.evpn.rt3` (53012);
  RT-4 → the table L2FM subscribes (`l2f_mpsc_evpn_rt4_tbl_rx_cb`,
  [02-l2fm.md](02-l2fm.md) §5).
- L2RIB subscribes/redists via `bgp_l2rib_send_redist_req()` `:3679`.
- Telemetry copy of the EVPN RIB: `bgp_mpsc_publish_evpn_nlri()` `bgp_dstore.c:846`
  → `bgp.rib.evpn.route`.

---

## 3. Origination — local state in, UPDATEs out

| What | Export fn (`bgp_evpn.c`) | Trigger |
|---|---|---|
| RT-2 (MAC / MAC-IP) | `bgp_evpn_export_rt2()` `:3463` (domain variant `:3162`, bulk `:3641`) | L2RIB best local MAC/MAC-IP; carries esi, seq_num, sticky, proxy, default_gw, e_tree_leaf, vtep_ip |
| RT-1 per-ES (EAD/ES) | `bgp_evpn_export_rt1_es()` `:2352` (from `bgp_evpn_export_all_mh()` `:2892`) | L2FM ES state |
| RT-1 per-EVI | `bgp_evpn_export_rt1_evi()` `:2653` | L2FM `l2f.esi.evi` |
| RT-3 (IMET) | `bgp_evpn_export_rt3()` `:3806` | L2FM VNI/tunnel up ([02-l2fm.md](02-l2fm.md) §4) |
| RT-4 (ES) | `bgp_evpn_export_rt4()` `:4092` | L2FM ES + router-IP (carries ES-import RT) |
| RT-5 (IP prefix) | params `bgp_evpn_set_export_ip_pfx_nlri_params()` `:7444` | L3 RIB routes with matching export RTs (`bgp_evpn_is_type5_export_allowed()` `:6788`) |

RD comes from the domain/NI: `bgp_ni_get_rd()`. L2RIB-sourced paths are tagged
`BGP_PATH_ID_L2RIB` (`bgp_evpn_set_export_rt2_nlri_params()` `:3060`); RIB-side
mirror: `PATH_ID_L2RIB_OFFSET 0x8000000` `routing/rib/include/rib.h:326`.

Attribute assembly for exports: `bgp_evpn_find_or_create_export_attrs()` `bgp_evpn.h:565`.

---

## 4. Extended communities cheat-sheet (encode points, `bgp_evpn.c`)

| Ext-comm | Type/Sub | Encode | Notes |
|---|---|---|---|
| **MAC Mobility** | 0x06/0x00 | `:7109-7123` | flags(1B: STATIC=sticky) + seq(4B); decode read at `:7713-7715` |
| ESI Label | 0x06/0x01 | `bgp_evpn_form_esi_label_extcomm()` `:6697` | flags=0 ⇒ all-active; label = `esi_ctx->sh_label.mpls` (split-horizon) |
| ES-Import RT | 0x06/0x02 | `bgp_evpn_form_es_import_rt()` `bgp_evpn.h:241` | last 6B of ESI; attached on RT-4 |
| Router MAC | 0x06/0x03 | `:7135-7142` | symmetric IRB — remote rmac for VNI L3 |
| L2 Attrs | 0x06/0x04 | `:7152-7183` | VPWS/MPLS: primary, control-word, flow-label, MTU |
| E-Tree | 0x06/0x05 | `bgp_evpn_form_etree_extcomm()` `:6740` | leaf bit |
| ARP/ND | 0x06/0x08 | `bgp_evpn_form_arp_nd_extcomm()` `:6654` | proxy bit |
| Tunnel Encap | 0x03/0x0C | `bgp_evpn_form_encap_extcomm()` `:6638` | VXLAN vs MPLS |
| Default GW | 0x03/0x0D | `bgp_evpn_form_default_gw_extcomm()` `:6681` | anycast-GW MAC routes |
| RTs (L2/L3) | 0x00/0x02… | attach `:6968` (L2), `:6986` (L3) | dedup/sort `:7213-7232` |

---

## 5. EVPN-aware best path

Registered as AF hooks (`bgp_evpn.c:8544-8545`):
`af_pre_bestpath_fn = bgp_evpn_precompare_path()` `:7695`,
`af_post_bestpath_addpaths_fn = bgp_evpn_post_bestpath_addpaths_cb()` `:7846` (VPWS
local-switching validation `:7881`).

For RT-2 MAC routes the precompare (lines `:7730-7815`) **overrides** standard
best-path:

```
1. local static (sticky + export)        wins
2. remote static (sticky)                wins
3. higher MAC-mobility seq_num           wins
4. seq equal → compare VTEP IPs          (duplicate-MAC signal — both sides
                                          advertising same MAC+seq)
```

Non-MAC routes fall through to standard BGP best-path. This is the *first* mobility
arbitration; L2RIB then applies its own producer-preference + dup-detect on top
([01-l2rib.md](01-l2rib.md) §4-5).

---

## 6. Debugging BGP-EVPN

| Tool | Where |
|---|---|
| NLRI publish debug | `BGP_NLRI_DEBUG()` `bgp_dstore.c:933` ("published NLRI … to mpsc") |
| RT-5 export debug | `BGP_ROUTE_EXPORT_DEBUG()` `bgp_evpn.c:7511` (encap/labels) |
| Import-skip debug | inside `bgp_evpn_should_import_path()` `:6511` |
| L2RIB seam errors | `af_error_counters.total_l2rib_error_count` (bumped at `:3219, :3700, :3851`) |
| Telemetry table | `bgp.rib.evpn.route` via `mpsctl` |

| Symptom | First place to look |
|---|---|
| Route received but not imported to VRF | RT filter: `bgp_evpn_get_rt_af()` mapping + NI import RTs; `should_import_path` debug |
| RT-2 in BGP but L2RIB never saw it | `mpsctl` `l2rib.client.evpn.rt2`; `total_l2rib_error_count` |
| Wrong winner between two VTEPs for one MAC | §5 precompare order — sticky? seq? then VTEP-IP compare |
| Sticky/static MAC moved anyway | MM ext-comm STATIC flag encode `:7116` vs peer's decode |
