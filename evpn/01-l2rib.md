# 10 — L2RIB: the MAC brain

`layer2/l2rib/` — owns all RT-2 (MAC, MAC-IP) state. Per producer it keeps **routes**;
per (vlan, mac) it elects a **best entry**; the winner is published to DPAL and (if
local) exported to BGP. Mobility sequence numbers, duplicate-MAC detection, and ESI
aliasing all live here.

The single most useful mental picture for this daemon:

```
                         INPUTS (routes, per producer)
   BGP RT-2 ──────────────┐                       ┌────────────── local learn
   (l2rib.client.evpn.rt2)│                       │ (kernel netlink / DPAL)
   BGP RT-1 (aliasing) ───┤                       ├────────────── static config
   ADJMGR adjacencies ────┤                       │
                          ▼                       ▼
                ┌────────────────────────────────────────┐
                │  l2rib_obj_mac_route_t  (per PRODUCER) │  ← LOCAL, BGP, STATIC,
                │  l2rib_obj_mac_ip_route_t              │    BGP_DERIVED, REMOTE…
                └────────────────────────────────────────┘
                          │  best-compute (producer pref + seq_num)
                          ▼
                ┌────────────────────────────────────────┐
                │  l2rib_obj_mac_t / l2rib_obj_mac_ip_t  │  ← ONE per (vlan,mac) /
                │  (the ENTRY: winner + mobility cache + │    (vlan,ip)
                │   duplicate-detect context)            │
                └────────────────────────────────────────┘
                   │                │                 │
                   ▼                ▼                 ▼
        publish l2rib.mac    export to BGP      /32 host route &
        → DPAL (FDB/ASIC)    (RT-2 out)         kernel neigh (MAC-IP)
```

**AOM** (abstract object manager, `infra/aom/`) is the in-process object database:
objects declare *dependencies* (a MAC route depends on its tunnel/ESI/L2NI), and AOM
calls your callback only when dependencies resolve. Most "why didn't X get
programmed" bugs are an unresolved AOM dependency.

---

## 1. Process skeleton

| What | Where |
|---|---|
| `main()` | `layer2/l2rib/app/l2rib_main.c:437` |
| Module init | `l2rib_modules_init()` `l2rib_main.c:262` |
| Consumers init | `l2rib_init_consumers()` `l2rib_consumer.c:37` (BGP, FIB v4/v6, DPAL, L3RIB) |
| MPS init | `l2rib_mpsc_init()` `l2rib_mpsc.c:1733` |
| Event loop | `event_base_dispatch()` `l2rib_main.c:537` |
| Timer wheel cb | `l2rib_twheel_timer_expired_cb()` `l2rib_main.c:392` (dup-freeze recovery etc.) |
| Producer registry | `l2rib_prod_init()` `l2rib_prod.c:450`; ids in `l2rib_producer_id_t` `l2rib_private.h:421` |

Producer preference (best-compute tiebreak #1): **LOCAL > BGP > BGP_DERIVED > STATIC > REMOTE > FIB**.

---

## 2. Core data structures (all in `layer2/l2rib/app/l2rib_private.h`)

| Struct | Ends at | Role / fields to know |
|---|---|---|
| `l2rib_global_ctx_t` | `l2rib_private.h:957` | `ev_base`, `mpsc_ctx`, `consumer_info[]`, `dup_ctx` (dup-detect timer wheel), `txl_h` (transaction list) |
| `l2rib_obj_mac_t` (ENTRY) | `:1612` | `best_prod_id`, `mobility_cache` (local/remote seq), `dup_ctx` (move_count, ifindex tree), `is_recovery_timer_expired`, `skip_bgp_adv`, flags `L2RIB_MAC_DUPLICATE / _REMOTE_DUPLICATE / _LOCAL_DUPLICATE` |
| `l2rib_mac_mobility_cache_t` | `:1590` | `local_seq_num` (incremented on relearn), `remote_seq_num` (last seen), checkpoint index for restart |
| `l2rib_obj_mac_route_t` (ROUTE) | `:1766` | `ifindex` (local), `esi`, `paths[L2RIB_MAX_PATHS]`+`path_count`, `seq_num`, `nhid`, `egress_type`, aliasing path counts |
| `l2rib_obj_mac_ip_t` | `:1823` area | entry: best producer per (table, afi, ip) |
| `l2rib_obj_mac_ip_route_t` | `:1881` area | `mac`, `paths[]`, `l3_ifindex` (SVI), `l3_vrf`, `is_local_resolved_via_remote_mac` (mobility corner!), `lnx_neigh_data` |
| `l2rib_obj_l2ni_t` | `:1161` | `vni`, labels, `mac_limit`, `dup_mac_action`, `pkt_action`, SVI info, `mobility_stats[]`, per-producer `stats[]` |
| `l2rib_obj_esi_t` | `:1368` | ESI: local `ifindex` or RT-1 `paths[]`, `oper_up`, SHG add/del path lists |
| `l2rib_obj_evi_esi_t` | `:1497` area | per-(EVI, ESI) RT-1 paths; `nhid` = intersection with parent ESI paths |
| `l2rib_path_container_t` | `:1214` area | path-id allocation: (RTEP, encap, label, cw, flow-label, domain) → `path_id` |
| `l2rib_nhid_container_t` | `:1302` area | NHID allocation: (encap, sorted egress_ids[]) → `nhid`. **Immutable — any change ⇒ new NHID** |
| `l2rib_obj_dup_detect_ctx_t` | `:870` | `t0_monotonic`, `move_count`, `total_move_count`, `local_ifindex_tree`, `shutdown_action_active` |
| `l2rib_obj_tunnel_t` | `:1471` area | tunnel anchor object, key = tunnel_id |
| `l2rib_obj_ir_route_t` | `:1932` area | RT-3 result: `pmsi_tunnel`, `nhid`, `egress_type` |
| `l2rib_obj_port_t` | `:1450` area | per-ifindex: `esi`, `up_state` |

Entry-vs-route is the load-bearing distinction: **routes** are per-producer inputs;
the **entry** is the per-key decision + all mobility/duplicate state. Routes come and
go with producers; the entry persists as long as anyone claims the MAC.

---

## 3. MAC entry lifecycle (`l2rib_mac_entry.c`)

| Step | Function | Where |
|---|---|---|
| Add/update entry | `l2rib_mac_entry_add()` | `l2rib_mac_entry.c:1878` — creates AOM object, restores `local_seq_num` from checkpoint DB after restart, MAC-limit check |
| Delete entry | `l2rib_mac_entry_delete()` | `l2rib_mac_entry.c:1983` |
| AOM resolve callback | `l2rib_mac_aom_cb()` | `l2rib_mac_entry.c:1640` — fires on ADD/UPDATE/DELETE after deps resolve; on DELETE frees checkpoint seq, tears down dup state |
| Publish best to DPAL | `l2rib_mpsc_publish_mac()` | `l2rib_mpsc.c:83` (called from `l2rib_mac_entry.c:888` and `:2104`) → table `l2rib.mac` (ObjCode 53005) |

Local learning input path: kernel netlink neigh events → `l2rib_rtnl_neigh_handler()`
(`l2rib_linux.c:213`, libnl setup in `l2rib_libnl.c`) → LOCAL producer route →
entry best-compute → export to BGP via `bgp_evpn_export_rt2()`
(see [03-bgp-evpn.md](03-bgp-evpn.md) §3).

---

## 4. Remote MAC route consumption (`l2rib_mac_route.c`)

```
BGP publishes l2rib.client.evpn.rt2 (53008)
  → l2rib_consumer.c subscription → l2rib_msg_parser.c decode
  → l2rib_evpn_rt2_msg (l2rib_private.h:2165): mac, tableid, esi, paths[], seq_num…
  → l2rib_mac_route_handler()        l2rib_mac_route.c:3338
       ├─ route update/delete for producer BGP
       ├─ path resolution: paths[] → path_ids (l2rib_path_id.c) → nhid (l2rib_nhid.c)
       │    (ESI set? intersect with RT-1 paths → aliasing — §8)
       └─ entry best-compute (l2rib_mac_best_compute_*) → mobility checks (§5)
            → l2rib_mpsc_publish_mac() → DPAL
```

Best-compute tiebreaks: producer preference → higher `seq_num` → BGP's own best-path
(already applied upstream, see [03-bgp-evpn.md](03-bgp-evpn.md) §7).

---

## 5. MAC mobility & duplicate detection

The constants (all `l2rib_private.h`):

| Constant | Value | Line |
|---|---|---|
| `L2RIB_DUP_DETECT_WINDOW` | 180 s | `:843` |
| `L2RIB_DUP_DETECT_MOVE_COUNT` | 5 moves | `:844` |
| `L2RIB_MAX_DUP_MAC_AUTO_RECOVERY_TIME` | 360 min | `:142` |

The machine:

```
            local↔remote move detected (seq bump / producer flip)
                            │  count in dup_ctx.move_count,
                            │  window starts at dup_ctx.t0_monotonic
                            ▼
        move_count >= 5 within 180s ?
                            │ yes
                            ▼
   ┌─────────────────── DUPLICATE ────────────────────┐
   │ entry flags: L2RIB_MAC_LOCAL_DUPLICATE /          │
   │              L2RIB_MAC_REMOTE_DUPLICATE           │
   │ l2ni.dup_mac_action: LOG | SHUTDOWN (port)        │
   │ l2ni.pkt_action: FLOOD | DROP                     │
   │ freeze: stop advertising moves; start timer       │
   └────────────┬──────────────────────────────────────┘
                │ 360 min  (timer wheel msg
                │  L2RIB_TWHEEL_MSG_TYPE_DUP_FREEZE_RECOVERY)
                ▼
   l2rib_mac_dup_mac_recover()    l2rib_mac_entry.c:1533
     sets is_recovery_timer_expired
     → l2rib_mac_duplicate_recovery()  (l2rib_mac_route.c)
         republish to DPAL + BGP, clear dup state
```

Code anchors:
- Recovery timer callback: `l2rib_mac_dup_mac_recover()` `l2rib_mac_entry.c:1533`.
- Intf-down-triggered recovery: `l2rib_mac_entry.c:1627` calls
  `l2rib_mac_duplicate_recovery()` with `L2RIB_DUP_MAC_CLEAR_INTF_DOWN`, using
  `skip_bgp_adv` to suppress advertisement during recovery.
- Dup context struct: `l2rib_obj_dup_detect_ctx_t` `l2rib_private.h:862-870`.
- Per-L2NI knobs arrive on `l2f.l2ni` (`dup_mac_action`, `pkt_action`) — set by L2FM.

> ⚠ **Known sharp edge (ANPN-31098 / ANPN-31103):** recovery paths that *republish*
> the frozen local MAC must first check the local attachment still exists. If the
> port went away (intf shut) or the L2NI was unbound while frozen, recovery must
> *withdraw*, not republish — INTF_DOWN handling alone does not cover it. When
> debugging "ghost local MAC after dup recovery", start at
> `l2rib_mac_duplicate_recovery()` and the `skip_bgp_adv` / `is_recovery_timer_expired`
> handling around `l2rib_mac_entry.c:1533-1640`.
> Full walk-through: [flows/flow-04-mac-mobility-dup-detect.md](flows/flow-04-mac-mobility-dup-detect.md).

---

## 6. Publishing south (what DPAL sees)

| Publish fn (`l2rib_mpsc.c`) | Table / Obj | Consumer |
|---|---|---|
| `l2rib_mpsc_publish_mac()` `:83` | `l2rib.mac` (53005) | DPAL → kernel FDB + ASIC |
| `l2rib_mpsc_publish_mac_ip()` `:113` | `l2rib.macip` (53014) | DPAL → kernel neigh (ARP suppress) |
| `l2rib_mpsc_publish_ir()` `:164` | `l2rib.ir.member` | DPAL/FIB → flood lists |
| NHID publishes (`l2rib_nhid.c`) | `l2rib.evpn.nhid` | FIB → overlay ECMP |

`l2rib.mac.dep_type`/`egress_id` encode the egress: local ifindex, tunnel_id, nhid
(ECMP), or MPLS underlay path — see [00-dstore-message-bus.md](00-dstore-message-bus.md) §2.

---

## 7. MAC-IP handling (`l2rib_mac_ip_entry.c`, `l2rib_mac_ip_route.c`)

Northbound: ADJMGR publishes `adjmgr.ipv4.adjs`/`v6` → parsed into
`l2rib_mac_ip_route_msg_t` (`l2rib_private.h:2176`: prod, table, afi, ip, mac,
l3_ifindex, l3_vrf, esi, seq) → LOCAL MAC-IP route → entry → publish
(`l2rib_mpsc_publish_mac_ip()` via `l2rib_mac_ip_entry.c:1041`) + export RT-2(MAC-IP)
to BGP.

Southbound: remote RT-2-with-IP → MAC-IP route (depends on the MAC entry for
ESI/seq resolution) → two outputs:
1. `l2rib.macip` to DPAL → kernel neighbor entry (**NUD_PERMANENT** — this is what
   ADJMGR later sees and skips as "static", `adjmgr_consumer_cb.c:390`), enabling
   ARP suppression.
2. /32 (or /128) host route into the L3 VRF toward RIB — the IRB symmetric-routing
   half (`l3_vrf`, `l3_ifindex` fields drive this).

Mobility probe support: `l2rib_probe.c` + `l2rib_neigh_probe_msg_t`
(`l2rib_private.h:2244`) — sends ARP/ND probes to verify whether a host actually
moved locally. See [flows/flow-03-mac-ip-irb.md](flows/flow-03-mac-ip-irb.md).

---

## 8. ESI & aliasing (`l2rib_esi.c`, `l2rib_evi_esi.c`, `l2rib_path_id.c`, `l2rib_nhid.c`)

```
RT-1 per-(EVI,ESI) paths (l2rib.client.evpn.rt1, 53018)   l2f.esi (local ES, 23011)
                 │                                              │
                 ▼                                              ▼
        l2rib_obj_evi_esi_t  ──── intersect paths ────  l2rib_obj_esi_t
                 │                                       (l2rib_esi_handler()
                 │                                        l2rib_esi.c:1627)
                 ▼
   resolved path set → l2rib_nhid_container_t → NHID  (l2rib_nhid_init() l2rib_nhid.c:327)
                 │
                 ▼
   remote MAC with ESI → egress = NHID (ECMP across all leaves on that ES) = ALIASING
```

- Path-id allocation: `l2rib_path_init()` `l2rib_path_id.c:306`; container encodes
  (RTEP, encap, label, control-word, flow-label, domain) → `path_id`.
- NHIDs are immutable; membership change allocates a new NHID and republishes the
  MACs — if you see mass MAC republish on one RT-1 change, this is why.
- `L2RIB_MAX_PATHS` = 4.
- Split-horizon (SHG) path lists live on `l2rib_obj_esi_t` (`shg_add_paths`/`shg_del_paths`).

Multihoming end-to-end: [flows/flow-05-multihoming-esi-df.md](flows/flow-05-multihoming-esi-df.md).

---

## 9. L2NI, MAC limit, tunnels, IR

- L2NI events (from L2FM `l2f.l2ni`, IFMGR SVI/VLAN): handler
  `l2rib_l2ni_handler()` (`l2rib_private.h:2530` decl; impl `l2rib_l2ni.c`).
  Config change triggers dependency walks over MAC/MAC-IP routes
  (`l2rib_l2ni_update_mac_route_deps()` `l2rib_private.h:2518`).
- MAC limit: `l2rib_l2ni_mac_limit.c`; over-limit MACs flagged
  `L2RIB_MAC_LIMIT_STATE` (0x8000).
- RT-3 / ingress replication: `l2rib_ir_route_handler()` `l2rib_ir_route.c:792`;
  msg `l2rib_ir_route_msg_t` `l2rib_private.h:2350`; result object holds
  `pmsi_tunnel` + `nhid`; members published via `l2rib_mpsc_publish_ir()`.
- Tunnel anchors: `l2rib_tunnels.c` (BGP tunnel table or L2FM static VXLAN).

---

## 10. Debugging L2RIB

| Tool | Where / what |
|---|---|
| Traces | LTTng: `l2rib:l2rib_error`, `l2rib:l2rib_debug`, `l2rib:l2rib_info` (`include/l2rib_tp.h`); debug gates `l2rib_err_debug` etc. `l2rib_private.h:222-226` |
| Show/oper | `l2rib_confd.c`, `l2rib_confd_debugs.c` — MAC table, mobility stats per L2NI (`mobility_stats[]`) |
| Txlist dump | `/var/log/arcos/l2rib_txlist_dump.txt` (`L2RIB_TXLIST_DUMPFILE` `l2rib_private.h:227`) — ordered object-change log; gold for sequencing bugs |
| MPS tables | `mpsctl` on `l2rib.mac` / `l2rib.macip` / `l2rib.client.evpn.rt2` — is the input there? is the output there? |
| Stats objects | `l2rib.producer.stats`, `l2rib.consumer.stats`, `l2rib.l2ni.stats` |
| Checkpoint | `l2rib_checkpoint.c` — seq_num persistence across restart; suspect it when seq numbers reset/jump after daemon restart |
| Heap | tcmalloc hooks `l2rib_main.c:19` (SIGUSR1 leak check) |

Triage cheat-sheet:

| Symptom | First place to look |
|---|---|
| MAC in BGP, not in kernel FDB | `mpsctl` `l2rib.mac` → present? yes: DPAL ([60](06-rib-fib-dpal.md) §2); no: AOM dep unresolved (tunnel/L2NI missing) |
| Local MAC not advertised | LOCAL route exists? (`l2rib_rtnl_neigh_handler`) → `skip_bgp_adv`? → dup/frozen? → `adv_mac_rt` on L2NI? |
| Wrong egress for remote MAC | decode `dep_type`/`egress_id`; ESI MAC? check EVI-ESI∩ESI path intersection (§8) |
| seq_num churn / flap | [flows/flow-04](flows/flow-04-mac-mobility-dup-detect.md); `mobility_stats[]` per L2NI |
