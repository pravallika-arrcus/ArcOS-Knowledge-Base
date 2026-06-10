# 60 — RIB → FIB → DPAL: the southbound pipeline

Three stages between "the control plane decided" and "packets forward":
**RIB** (`routing/rib/`) holds per-VRF IP routes and EVPN tunnels, **FIB**
(`forwarding/fib/`) resolves them into forwarding-ready paths, **DPAL** (`dpal/`)
programs the Linux kernel and/or the ASIC through plugins.

```
  BGP (RT-5, RT-2 IP half)    L2RIB (/32 host rts, NHIDs)    L2FM (tunnels/VNIs)
            │                          │                          │
            ▼                          ▼                          ▼
   ┌──────────────────────────────────────────────────────────────────┐
   │ RIB   per-VRF tables · rib_route_msg_t carries vni_id/tunnel_id/ │
   │       overlay_ifindex · EVPN domains tracked in AVL tree         │
   └──────────────────────────────────────────────────────────────────┘
            │ resolved routes + tunnels (client tables)
            ▼
   ┌──────────────────────────────────────────────────────────────────┐
   │ FIB   fib_path_vxlan_t (tunnel_id, vni_id) · fib_tunnel ·        │
   │       publishes nexthops/tunnels/routes to DPAL over ML          │
   └──────────────────────────────────────────────────────────────────┘
            │ fib.* tables                        l2rib.mac / l2rib.macip
            ▼                                     (direct from L2RIB!)
   ┌──────────────────────────────────────────────────────────────────┐
   │ DPAL  common layer (decode, AOM)  →  plugins:                    │
   │        lxkernel (netlink FDB/neigh/vxlan)  ·  bcm / intel (ASIC) │
   └──────────────────────────────────────────────────────────────────┘
            ▼                                 ▼
     Linux kernel (slow path)           ASIC (fast path)
```

Note the **two southbound lanes**: IP routes go L2RIB/BGP → RIB → FIB → DPAL, but
**MAC and MAC-IP objects go straight L2RIB → DPAL** (`l2rib.mac`/`l2rib.macip`).
Different lanes ⇒ different failure modes ⇒ check the right table.

---

## 1. RIB — EVPN touchpoints (`routing/rib/`)

| What | Where |
|---|---|
| Route msg carries EVPN ctx | `rib_route_msg_t` `app/rib_msg.h:71-92` — `vni_id`, `tunnel_id`, `overlay_ifindex` |
| Path msg | `rib_path_msg_t` `rib_msg.h:41-57` — incl. `rtep_mac` (remote router-MAC for symmetric IRB) |
| Tunnel msg | `rib_tunnel_msg_t` `rib_msg.h:213-234` — id, encap, `ltep_ip`/`rtep_ip`, domain |
| Encap enum | `rib_tunnel_encap_t` `include/rib.h:124-130` (`RIB_TUNNEL_ENCAP_VXLAN=1`, MPLS=2) |
| Clients | `include/rib.h:18-41` — `RIB_CLIENT_BGP` `:25`, `RIB_CLIENT_L2FM` `:31` |
| L2RIB path-id space | `PATH_ID_L2RIB_OFFSET 0x8000000` `include/rib.h:326` — distinguishes L2RIB-installed /32s |
| EVPN domains | `app/rib_evpn_domain.h:22-103` (AVL by domain_id); msg `rib_evpn_domain_msg_t` `rib_msg.h:350-354`, event `RIB_MSG_EVPN_DOMAIN` `:386` |

Client-facing dstore schemas: `dstore/objects/rib/client.rib.*.json`
(`client.rib.ipv4.route`, `client.rib.route.paths`, RNH req/resp — the RNH tables are
what L2FM subscribes to for VTEP reachability, [02-l2fm.md](02-l2fm.md) §1).

## 2. FIB — resolve & hand off (`forwarding/fib/`)

| What | Where |
|---|---|
| DPAL connection | `fib_ml_info_t.dpal_conn` `app/fib.h:171-177`; init `app/fib_ml.c:2290-2315` |
| Publish APIs | `fib_publish_nexthop_data()` / `fib_publish_tunnel_data()` / `fib_publish_vxlan_path_data()` `app/fib_publish_int.h:15-59` |
| NHT to DPAL | `fib_publish_v4nht_to_dpal()` etc. `app/fib_platform.c:491-495` (platform ops `:17-87`) |
| VXLAN path | `fib_path_vxlan_t` `app/fib_path.h:72-78` — `tunnel_id`, `vni_id`, tunnel ptr |
| VXLAN tunnel | `fib_ipv4_vxlan_tunnel_t` `app/fib_tunnel.h:36-44` — ltep/rtep, UDP ports |
| Msg types | `FIB_MSG_V4_TUNNEL` / `FIB_MSG_V4_L2VPN_PATH` `app/fib_msg_v4.h:25,35` |

FIB also answers L2RIB's overlay-ECMP needs: NHIDs from `l2rib.evpn.nhid`
materialize as `fib.egressid.*` objects (`dstore/objects/fib/`).

## 3. DPAL — the abstraction seam (`dpal/`)

```
dpal/
├── common/app/      platform-independent: dstore subscriptions, decode, AOM,
│                    plugin manager (dpal_plugin_mgr.h), MAC-learn thread
│                    (dpal_mac_learning_ctx_t  common/app/dpal.h:206-216)
├── plugin/lxkernel/ Linux kernel via netlink  ← the "slow path programmer"
├── plugin/bcm/      Broadcom SDK              ← ASIC fast path
├── plugin/intel/    Intel/Barefoot
└── plugin/mock/     UT
```

Worker context holds the plugin handle: `dpal_worker_ctxt_t` `common/app/dpal.h:163-204`
(`plugins_ctxt` `:166`, `aom_ctxt` `:165`). Common layer decodes objects → AOM →
routed to plugin per unit/device.

**MAC programming (from `l2rib.mac`)** — lxkernel plugin:
- `lxk_mac_route_init()` `plugin/lxkernel/app/lxkernel_mac.c:30`; object
  `lxk_mac_obj_t` `:94-150` mirrors the dstore schema (mac, vlan, vni, egress_id,
  encap, label, nh); bridge resolution `:67-84` → netlink FDB
  (`lxkernel_libnl.h`).
- FDB query helpers: `dpal_fdb_get_mac_tbl_entry()` `common/app/dpal_mac_tbl.h:27`.
- VXLAN remote-MAC FDB (`dst` pointing at the VTEP):
  `lxk_vxlan_path_fdb_add()/lookup()/remove()`
  `plugin/lxkernel/app/lxkernel_vxlan_path_fdb.c:88/:26/:45` (init `:76`).
- Local learning back-feed: `dpal_mac_learning_ctx_t` thread — hardware-learned
  MACs travel DPAL → L2RIB as LOCAL routes.

**Tunnels/VTEPs**: `include/dpal/ds_global_vxlan_tunnel.h`,
`ds_global_vxlan_v4_tunnel.h`; BCM-side `bcm.evpn.*` objects
(`dstore/objects/dpal/bcm.evpn.*.json` — iml, ir.member, shg.esi, overlay ecmp…).

**Anycast/router MAC**: `include/dpal/ds_dpal_vmac.h` (from IFMGR,
[05-ifmgr.md](05-ifmgr.md) §3); router-MAC `ds_global_mac_encap.h`,
`ds_bcm_xgs_rtr_mac.h`.

## 4. Debugging the pipeline

Walk the lanes with `mpsctl` in order — the first missing object names the culprit:

| Lane | Order of tables to check |
|---|---|
| Remote MAC (L2 lane) | `l2rib.client.evpn.rt2` → `l2rib.mac` → kernel `bridge fdb show` / ASIC dump |
| Remote MAC-IP (suppress) | `l2rib.client.evpn.rt2` → `l2rib.macip` → `ip neigh` (NUD_PERMANENT) |
| RT-5 / host route (L3 lane) | BGP import → `client.rib.*route*` → `fib.*route*` → kernel `ip route` / ASIC |
| Flood list | `l2rib.client.evpn.rt3` → `l2rib.ir.member` → vxlan FDB `00:00:00:00:00:00` dst entries |
| Tunnel | `l2f.ltep`/`l2f.vni` → `fib.tunnel` → `ip -d link show type vxlan` |

Common gotchas:
- Kernel FDB right but ASIC wrong (or vice versa) ⇒ plugin-level divergence — compare
  lxkernel objects vs `bcm.*` objects for the same key.
- Egress resolves to nothing ⇒ check `dep_type` chain: mac → tunnel/nhid → fib egress.
