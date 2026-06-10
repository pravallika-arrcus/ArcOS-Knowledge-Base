# Flow 03 — MAC-IP: ARP learn → RT-2(MAC-IP) → ARP suppression & /32 host route

*The IRB story: how an IP↔MAC binding learned from one ARP turns into (a) ARP
suppression fabric-wide and (b) a routable /32 host entry in the IP-VRF.*

## Northbound (the leaf where the host lives)

```
 host answers/sends ARP (e.g. triggered by a ping to the anycast GW)
        │ (1)
        ▼
╔═══════════════╗ (2) kernel neigh entry (REACHABLE)
║ Linux kernel  ║ ──netlink RTM_NEWNEIGH──► ┌──────────┐
╚═══════════════╝                           │  ADJMGR  │ (3) filter + state machine
                                            └──────────┘
                                                  │ (4) adjmgr.ipv4.adjs (1101)
                                                  ▼
                                            ┌──────────┐ (5) LOCAL MAC-IP route
                                            │  L2RIB   │     (joins the MAC entry)
                                            └──────────┘
                                              │            │
                              (6) l2rib.macip │            │ (7) bgp_evpn_export_rt2(mac+ip)
                                  → DPAL      ▼            ▼
                                          kernel/HW     BGP → fabric (RT-2 MAC-IP,
                                                        + ARP/ND ext-comm if proxy)
```

| # | Code anchor |
|---|---|
| 2-3 | `adjmgr_nl_neighbor_change_cb()` `infra/adjmgr/app/adjmgr_libnl.c:170` (filters `:205-217`); state machine `adjmgr_handle_neigh_msg()` `adjmgr_consumer_cb.c:1076` |
| 4 | `adjmgr_dstore_publish_v4adj_data()` `adjmgr_dstore.c:20` |
| 5 | msg `l2rib_mac_ip_route_msg_t` `layer2/l2rib/app/l2rib_private.h:2176`; entry/route in `l2rib_mac_ip_entry.c` / `l2rib_mac_ip_route.c` |
| 6 | `l2rib_mpsc_publish_mac_ip()` `l2rib_mpsc.c:113` → `l2rib.macip` (53014) |
| 7 | `bgp_evpn_export_rt2()` `routing/bgp/src/bgp_evpn.c:3463` with ip set; ARP/ND ext-comm `:6654` |

## Southbound (every other leaf)

```
 RT-2(MAC-IP) arrives ──► BGP demux: RT_AF_EVPN + RT_AF_EVPNv4/v6 (dual import!)
        │                              bgp_evpn_get_rt_af()  bgp_evpn.c:27
        ▼
   ┌──────────┐  remote MAC-IP route (depends on the MAC entry for ESI/seq)
   │  L2RIB   │
   └──────────┘
      │ (a) l2rib.macip → DPAL → kernel neigh **NUD_PERMANENT**
      │       = ARP SUPPRESSION: local SVI answers ARP for the remote host
      │       (ADJMGR sees it, marks static_entry, exempts from limits
      │        adjmgr_consumer_cb.c:390 / :330 — no re-origination loop)
      │
      └─ (b) /32 (or /128) host route into l3_vrf toward RIB
              (l2rib_obj_mac_ip_route_t.l3_vrf / l3_ifindex)
              → RIB (PATH_ID_L2RIB_OFFSET rib.h:326) → FIB → DPAL
              = symmetric IRB routing to the host via the VTEP
```

The anycast gateway makes this work at L3: every leaf's SVI shares the same GW
MAC/IP ([05-ifmgr.md](../05-ifmgr.md) §3), so the host's traffic is always routed by
its local leaf, while the /32s steer the return path.

## Mobility wrinkle

`is_local_resolved_via_remote_mac` on the MAC-IP route
(`l2rib_private.h` ~`:1881`) marks the case where a local ARP exists but the MAC's
best entry is remote — i.e. mid-move. The prober (`l2rib_probe.c`,
`l2rib_neigh_probe_msg_t` `l2rib_private.h:2244`) sends ARP/ND to confirm whether
the host truly lives here before flipping. See
[flow-04](flow-04-mac-mobility-dup-detect.md).

## Debug checklist

| Question | Check |
|---|---|
| Local side originated MAC-IP? | `ip neigh` (dynamic, not FAILED) → `mpsctl adjmgr.ipv4.adjs` → `l2rib.macip` (`producer=LOCAL`) → BGP RT-2 has IP |
| Remote suppression working? | `ip neigh \| grep PERMANENT` on remote leaf; `arp_suppress` set in `l2f.l2ni`? |
| /32 in VRF? | `ip route show vrf <v>` ; RIB client table; path-id has L2RIB offset |
| MAC-IP but no MAC? | MAC-IP route depends on MAC entry — check flow-02 first |

Related: [04-adjmgr.md](../04-adjmgr.md) · [01-l2rib.md](../01-l2rib.md) §7 ·
[06-rib-fib-dpal.md](../06-rib-fib-dpal.md).
