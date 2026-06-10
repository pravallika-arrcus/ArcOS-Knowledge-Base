# 40 — ADJMGR: the ARP/ND feeder

`infra/adjmgr/` — small, single-purpose daemon: watch the kernel's neighbor tables
(ARP/ND), keep a clean adjacency DB, and publish IP↔MAC bindings on MPS. It is the
bridge between *"a host spoke on the wire"* and L2RIB originating a **MAC-IP RT-2**.

```
 host ARPs/NDs ──► kernel neigh table ──netlink──► ADJMGR ──MPS──► L2RIB
                        ▲                                            │
                        │ NUD_PERMANENT writes                       ▼
                        └───────────── DPAL/L2RIB (remote MAC-IPs) MAC-IP RT-2
                                                                    origination
```

## 1. Process skeleton

| What | Where |
|---|---|
| `main()` | `infra/adjmgr/app/adjmgr_main.c:241` |
| Event base | `adjmgr_init_event_base()` `:186`; dispatch `:387` |
| Work queue | eventfd consumer `adjmgr_consumer_handler_cb()` (reg `:206-210`) |
| Netlink thread | `adjmgr_libnl_thread_cb()` `adjmgr_libnl.c:444` (own event base `:465`) |

## 2. Kernel learning (netlink) — `adjmgr_libnl.c`

- Init: `adjmgr_libnl_init()` `:417` with filters `:425`
  (`KS_NL_LEARN_FILTER_INTERNAL_LINKS | _BRIDGE_FDB | _INTERNAL_LINKS_FOR_NEIGHBORS`).
- Neighbor event callback: `adjmgr_nl_neighbor_change_cb()` `:170`.
  - Drops: `NUD_FAILED`, null MAC, self-MAC, VXLAN/mgmt interfaces (`:205-217`).
  - Queues `adjmgr_neigh_msg_t` to the work queue (`adjmgr_post_workqueue_msg()` `:322`).

## 3. Adjacency DB — `adjmgr_private.h`

- `adjmgr_adj_t` (v4) `:94-106`, `adjmgr_v6adj_t` `:108-121`: IP+ifindex key, dmac,
  `vrf_tableid`, state, `static_entry`, timestamps, per-AF AVL trees `:163`.
- State machine in `adjmgr_consumer_cb.c`: `adjmgr_handle_neigh_msg()` `:1076`
  routes to `adjmgr_handle_v4adj_up/down/stale_event()` (and v6 equivalents).
  NUD_STALE drives probing (`:1090-1106`); VRRP interfaces redirected to master
  (`:414-430`).

## 4. Publishing for L2RIB — `adjmgr_dstore.c`

| Fn | Where | Table / object |
|---|---|---|
| `adjmgr_dstore_publish_v4adj_data()` | `:20` (UPD `:42`, DEL `:58`) | `adjmgr.ipv4.adjs` — `adjmgr.ipv4.adj` ObjCode 1101 |
| `adjmgr_dstore_publish_v6adj_data()` | `:73` (UPD `:94`, DEL `:110`) | `adjmgr.ipv6.adjs` — `adjmgr.ipv6.adj` ObjCode 1888 |

Attributes: ip, ifindex, tableid (keys) + mac_address, static_entry. Table names
defined in `infra/adjmgr/include/adjmgr.h:26-27`.

## 5. The EVPN loop-avoidance detail

Remote MAC-IPs are written into the kernel by L2RIB/DPAL as **NUD_PERMANENT**
neighbors (for ARP suppression). ADJMGR sees those too — it marks
`static_entry = (state & NUD_PERMANENT)` (`adjmgr_consumer_cb.c:390`) and they are
**exempt from cache limits** (`:330`), and L2RIB will not re-originate them as local.
If a remote host's adjacency ever turns *dynamic* on a leaf, that's a sign the host
genuinely spoke locally (true MAC move) — or a missed PERMANENT programming.

## 6. Debugging

| Symptom | Look at |
|---|---|
| MAC-IP RT-2 never originated for a local host | kernel: `ip neigh show` — entry exists & not FAILED? then `mpsctl` `adjmgr.ipv4.adjs` — published? filters at `adjmgr_libnl.c:205-217` |
| Adjacency exists but wrong VRF | `vrf_tableid` in the published object; VRRP redirect `:414-430` |
| ARP suppression not working | the *remote* side: `l2rib.macip` programming (see [01-l2rib.md](01-l2rib.md) §7), NUD_PERMANENT present in kernel? |
