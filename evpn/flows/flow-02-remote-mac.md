# Flow 02 — Remote RT-2 received → hardware programmed (southbound)

*A peer leaf advertised a MAC. This box must forward to it through the right tunnel.*

```
 UPDATE from RR (often 2 copies — one per spine)
        │ (1)
        ▼
  ┌──────────┐ (2) parse NLRI → RT filter → bestpath (incl. MAC-mobility precompare)
  │   BGP    │
  └──────────┘
        │ (3) publish l2rib.client.evpn.rt2 (53008): mac, tableid, paths[], seq, esi
        ▼
  ┌──────────┐ (4) BGP-producer route; paths[] → path_ids → (esi? nhid) 
  │  L2RIB   │ (5) entry best-compute + mobility/dup checks
  └──────────┘
        │ (6) l2rib.mac (53005): dep_type/egress_id = tunnel | nhid
        ▼
  ┌──────────┐ (7) common decode → plugin fan-out
  │   DPAL   │
  └──────────┘
     │              │
     ▼ (8a)         ▼ (8b)
 kernel FDB      ASIC (bcm/intel)
 (vxlan dst=VTEP)
```

## Stage by stage, with code

| # | What happens | Code anchor |
|---|---|---|
| 1-2 | NLRI extract; import-RT check; EVPN best-path (sticky > seq > vtep-ip) | `bgp_evpn_nlri_mac_extract()` `routing/bgp/src/bgp_evpn.c:4377`; `bgp_evpn_get_rt_af()` `:27`; `bgp_evpn_precompare_path()` `:7695` |
| 3 | Winning path(s) downloaded to L2RIB | `bgp_l2rib_recv_evpn_rt2()` `bgp_l2rib.c:2242` → `bgp_l2rib_process_evpn_rt2()` `:1927` |
| 4 | L2RIB consumes; path containers allocated (RTEP+encap+label → path_id); ESI routes get NHID via EVI-ESI∩ESI | `l2rib_mac_route_handler()` `layer2/l2rib/app/l2rib_mac_route.c:3338`; paths `l2rib_path_id.c:306`; nhid `l2rib_nhid.c:327` |
| 5 | Entry best-compute across producers; mobility seq compared; dup-detect window updated | [01-l2rib.md](../01-l2rib.md) §4-5 |
| 6 | Best published with egress reference | `l2rib_mpsc_publish_mac()` `l2rib_mpsc.c:83` — decode `dep_type` to know if `egress_id` is tunnel_id / nhid / ifindex |
| 7-8a | lxkernel plugin programs bridge FDB entry pointing at vxlan netdev w/ remote dst | `lxk_mac_obj_t` `dpal/plugin/lxkernel/app/lxkernel_mac.c:94-150`; vxlan path FDB `lxkernel_vxlan_path_fdb.c:88` |
| 8b | ASIC plugin programs the equivalent (bcm.evpn.* objects) | `dstore/objects/dpal/bcm.evpn.*` |

**Prerequisite objects** (if any is missing, the MAC waits as an unresolved AOM dep):
tunnel to the RTEP (from RT-3 flood/tunnel setup — `l2rib_obj_tunnel_t`,
[01-l2rib.md](../01-l2rib.md) §9), the L2NI (`l2f.l2ni`), and for ESI MACs the RT-1
paths ([flow-05](flow-05-multihoming-esi-df.md)).

## Debug checklist (in flow order)

1. BGP has the route + correct best path? Two spine copies both present?
2. `mpsctl` `l2rib.client.evpn.rt2` — did BGP hand it down? (if not: import RTs,
   `total_l2rib_error_count` `bgp_evpn.c:3219` area)
3. `mpsctl` `l2rib.mac` — best entry exists? `producer=BGP`? egress decodes to a
   live tunnel/nhid? (if entry missing but rt2 present: unresolved dependency —
   tunnel? L2NI? RT-1?)
4. `bridge fdb show | grep <mac>` — kernel programmed, dst = remote VTEP?
5. ASIC dump — matches kernel?

Related: [03-bgp-evpn.md](../03-bgp-evpn.md) §2 · [01-l2rib.md](../01-l2rib.md) §4 ·
[06-rib-fib-dpal.md](../06-rib-fib-dpal.md) §3.
