# Flow 01 — Local MAC learn → RT-2 advertised (northbound)

*A host comes alive on a local access port. Eight hops later the whole fabric knows.*

```
 host frame on port
        │ (1)
        ▼
╔═══════════════╗ (2) bridge FDB learn       ┌──────────┐
║ Linux kernel  ║ ──RTM_NEWNEIGH netlink───► │  L2RIB   │ (3)
╚═══════════════╝                            └──────────┘
   ▲                                            │ (4) LOCAL route → entry best-compute
   │ (also: HW-learned MACs                     │     seq_num from mobility_cache
   │  arrive via DPAL learn thread)             ├──────────────► l2rib.mac (53005) → DPAL (5)
                                                ▼
                                       bgp_evpn_export_rt2()  (6)
                                                │
                                                ▼
                                          ┌──────────┐ (7) RT-2 + MM ext-comm(seq),
                                          │   BGP    │     RTs, encap ext-comm
                                          └──────────┘
                                                │ (8) UPDATE to RRs/peers
                                                ▼
                                            the fabric
```

## Stage by stage, with code

| # | What happens | Code anchor |
|---|---|---|
| 1 | Frame ingress on access port; precondition: port is a bridge member | IFMGR built it: `ifmgr_lnx_add_svi_member()` `infra/ifmgr/app/ifmgr_libnl.c:2417` |
| 2 | Kernel bridge learns src MAC into FDB (or ASIC learns → DPAL learn thread) | DPAL: `dpal_mac_learning_ctx_t` `dpal/common/app/dpal.h:206` |
| 3 | L2RIB netlink handler picks up the neighbor/FDB event | `l2rib_rtnl_neigh_handler()` `layer2/l2rib/app/l2rib_linux.c:213` (libnl setup `l2rib_libnl.c`) |
| 4 | LOCAL producer route created → MAC entry add/update; seq restored from checkpoint on restart; MAC-limit checked | `l2rib_mac_entry_add()` `l2rib_mac_entry.c:1878`; AOM cb `l2rib_mac_aom_cb()` `:1640` |
| 5 | Best entry (LOCAL wins producer preference) published south | `l2rib_mpsc_publish_mac()` `l2rib_mpsc.c:83` → `l2rib.mac` w/ `dyn=true` |
| 6 | Export to BGP with esi/seq/sticky/vlan | `bgp_evpn_export_rt2()` `routing/bgp/src/bgp_evpn.c:3463` |
| 7 | NLRI formed `RD:[2][ETI][MAC]`, MAC-mobility ext-comm encoded (seq, sticky), RTs attached | prefix `bgp_evpn_form_rt2_prefix()` `:2973`; MM ext-comm `:7109-7123`; RT attach `:6968` |
| 8 | UPDATE out; telemetry copy published | `bgp_mpsc_publish_evpn_nlri()` `bgp_dstore.c:846` |

## Preconditions that silently break this flow

- **L2NI must exist and allow advertisement**: `l2f.l2ni.adv_mac_rt` true
  ([02-l2fm.md](../02-l2fm.md) §2). No L2NI → L2RIB has no table for the VLAN.
- **MAC limit not exceeded**: over-limit MACs get `L2RIB_MAC_LIMIT_STATE`
  ([01-l2rib.md](../01-l2rib.md) §9).
- **Not frozen as duplicate**: `skip_bgp_adv` / dup flags suppress export
  ([flow-04](flow-04-mac-mobility-dup-detect.md)).
- **MAC learning enabled** on the L2NI (`l2f.l2ni.mac_learning`).

## Debug checklist (in flow order)

1. `bridge fdb show | grep <mac>` — kernel learned it?
2. `mpsctl` `l2rib.mac` — entry with `dyn=true`, `producer=LOCAL`, sane `seq_num`?
3. L2RIB show/oper (MAC table per L2NI) — flags? duplicate? limit?
4. BGP: RT-2 in local EVPN table? seq matches? (`bgp.rib.evpn.route` telemetry table)
5. Peer received it? If local-only: check export RTs on the NI.

Related: [01-l2rib.md](../01-l2rib.md) §3 · [03-bgp-evpn.md](../03-bgp-evpn.md) §3 ·
MAC-IP variant of this flow: [flow-03](flow-03-mac-ip-irb.md).
