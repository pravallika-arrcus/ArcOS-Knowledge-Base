# 00 — The Glue: dstore objects over MPS pubsub

Every EVPN daemon (BGP, L2RIB, L2FM, ADJMGR, IFMGR, RIB, FIB, DPAL) is a separate
Linux process. Nothing shares memory. **All inter-daemon state flows as typed
"dstore objects" published to tables on MPS** (Mbroker Pub/sub Service). If you
understand this one mechanism, every arrow in every diagram in this KB becomes
concrete and inspectable.

```
  ┌──────────┐  publish(obj)   ┌─────────────────┐  notify(obj)   ┌──────────┐
  │ Producer │ ───────────────►│       MPS       │───────────────►│ Consumer │
  │ (e.g.    │                 │  (msg broker,   │                │ (e.g.    │
  │  L2RIB)  │◄──── ack ───────│  per-table DB,  │                │  DPAL)   │
  └──────────┘                 │  replay/restart)│                └──────────┘
                               └─────────────────┘
        objects are schema'd: */dstore/objects/*.json  →  codegen'd C accessors
```

---

## 1. The pieces

| Piece | Where | What it is |
|---|---|---|
| Pubsub spec | `infra/pubsub/doc/spec.txt` | Design doc: publisher/subscriber libs + MPS broker, restartable, mark-and-sweep reconciliation on producer restart |
| MPS broker | `infra/pubsub/mps/` | The broker service itself |
| Client libs | `infra/pubsub/mpsc/` | What daemons link (`*_mpsc_init()` in every daemon) |
| `mpsctl` | `infra/pubsub/mpsctl/` | **CLI to dump live tables — your #1 debugging tool** |
| Object schemas | `<component>/dstore/objects/*.json` + aggregated under `dstore/objects/` | One JSON per object type: `ObjType`, `ObjCode`, keyed+typed attributes |
| Codegen | `codegen.make`, `dstore_codes_util.py` | JSON → C structs + `ds_<obj>_<attr>_get/set()` accessors + `mps_<obj>_publish_obj_blocking()` |

Key properties (from the spec):
- **Consistency**: publishes are acked/replicated; survives publisher, MPS, and consumer restart.
- **Mark-and-sweep**: when a producer restarts, MPS reconciles its old objects with
  the re-published set — this is why "stale object after restart" bugs are usually a
  missing re-publish/withdraw, not a bus problem.
- A table can have multiple publishers (keys get tagged with a 4-byte client id).

---

## 2. Reading an object schema

Example — the most important object in the EVPN stack, the **best-MAC** that L2RIB
publishes for DPAL ([layer2/l2rib/dstore/objects/l2rib.mac.json](../../arrcus_sw/layer2/l2rib/dstore/objects/l2rib.mac.json)):

```
ObjType: "l2rib.mac"      ObjCode: 53005       Key: (vlan_id, mac)
├─ dyn            bool    true for locally-learnt MAC
├─ dep_type       uint32  dstore TABLE CODE of the dependency → defines egress_id meaning
├─ egress_id      uint64  ifindex | tunnel_id | nhid(ecmp) | underlay path — per dep_type
├─ seq_num        uint32  MAC-mobility sequence number
├─ producer       enum    l2rib.producer (LOCAL/BGP/STATIC/…)
├─ rtep_ip        union   remote VTEP IP when egress is a tunnel
├─ mac_move_type  enum    l2rib.macmove — move classification on this update
├─ is_duplicate   bool    set when this node detected the MAC as duplicate
├─ mac_learn_status enum  MAC_LEARN_PENDING=1 / MAC_LEARN_FWD=2
├─ encap_type     enum    VXLAN vs MPLS
├─ egress_label / egress_nh_ipv4_addr   (MPLS underlay case)
├─ is_sticky / is_valid / l2_only / e_tree_leaf
```

The `dep_type` + `egress_id` pattern recurs everywhere: an object points at *another
object* (a tunnel, an interface, an ECMP group) by its table code + id, and consumers
(DPAL) resolve the reference. When a forwarding entry looks wrong, decode `dep_type`
first — it tells you what `egress_id` even means.

---

## 3. EVPN object catalog (the ones that matter)

### Northbound + control (BGP ↔ L2RIB ↔ L2FM)

| Object (`ObjType`) | Code | Key | Producer → Consumer | Carries |
|---|---|---|---|---|
| `l2rib.client.evpn.rt2` | 53008 | (mac_route, tableid, mac, ip_addr) | BGP → L2RIB | RT-2 paths, seq_num, ESI, sticky, default_gw, proxy, domain |
| `l2rib.client.evpn.rt1` | 53018 | (esi, tableid) | BGP → L2RIB | per-(EVI,ESI) path list for aliasing |
| `l2rib.client.evpn.rt3` | 53012 | (tableid, ip_addr) | BGP → L2RIB / L2FM → L2RIB | IMET path (tunnel + VNI/label) |
| `bgp.rib.evpn.route` | — | NLRI | BGP → telemetry | full EVPN RIB view |
| `l2f.l2ni` | 23009 | l2ni_id | L2FM → L2RIB/DPAL/… | MAC-VRF: VNI, LTEP, anycast-GW MAC, arp_suppress, mac_limit, dup_mac_action, SVI info |
| `l2f.esi` | 23011 | esi | L2FM → L2RIB | local ES: ifindex, oper_up, member L2NIs |
| `l2f.esi.evi` | 23012 | (esi, l2ni_id) | L2FM → BGP/L2RIB | drives RT-1/RT-4 origination (router IP) |
| `l2f.vp.df` | 23013 | (vlan_id, ifindex, vni_id) | L2FM → dataplane | DF election result per virtual port |
| `l2f.vni` | 23089 | vni_id | L2FM → DPAL/RIB | VNI ↔ VLAN ↔ tunnel binding, router_mac |
| `l2f.ltep` | 23003 | tep_id | L2FM → DPAL | local VTEP: source IP, encap, vrf |

### Host learning (kernel → control plane)

| Object | Code | Key | Producer → Consumer | Carries |
|---|---|---|---|---|
| `adjmgr.ipv4.adj` | 1101 | (ipv4addr, ifindex, tableid) | ADJMGR → L2RIB | mac_address, static_entry |
| `adjmgr.ipv6.adj` | 1888 | (ipv6addr, ifindex, tableid) | ADJMGR → L2RIB | mac_address, static_entry |
| `ifmgr.if` | 2207 | ifindex | IFMGR → everyone | admin/link status, type, parent, vlan |
| `ifmgr.vlan` | 2209 | vlan_id | IFMGR → L2FM/L2RIB | tagged/untagged member lists |

### Southbound (control plane → forwarding)

| Object | Code | Key | Producer → Consumer | Carries |
|---|---|---|---|---|
| `l2rib.mac` | 53005 | (vlan_id, mac) | L2RIB → DPAL | best MAC: egress, seq, dup, encap (see §2) |
| `l2rib.macip` | 53014 | (vlan_id, ip_addr) | L2RIB → DPAL | best MAC-IP for ARP-suppress / kernel neigh |
| `l2rib.ir.member` | — | (tableid, afi, ip) | L2RIB → DPAL/FIB | ingress-replication flood-list member |
| `l2rib.evpn.nhid` | — | nhid | L2RIB → FIB | overlay ECMP definition (path set) |
| `fib.tunnel`, `fib.*route*` | — | — | FIB → DPAL | resolved tunnels/routes |
| `ds_dpal_vmac` | — | — | IFMGR → DPAL | anycast-gateway virtual MAC |

> Full schema files: `layer2/l2rib/dstore/objects/`, `dstore/objects/layer2/l2f/`,
> `dstore/objects/{adjmgr,ifmgr,rib,fib,dpal}/`.

---

## 4. How a daemon wires in (the universal pattern)

Every daemon follows the same shape — once you've seen one, you can navigate all:

```
main()
 ├── <X>_init modules / trees / containers
 ├── <X>_mpsc_init()          ← register with MPS as publisher
 │     ├── publisher init     → mps_<obj>_publish_obj_blocking() now usable
 │     └── subscriber init    → register per-table rx callbacks
 └── event_base_dispatch()    ← libevent loop; MPS notifications arrive as events
```

Concrete anchors:

| Daemon | mpsc init | Sub-callback example |
|---|---|---|
| L2RIB | `l2rib_mpsc_init()` `layer2/l2rib/app/l2rib_mpsc.c:1733` | consumers in `l2rib_consumer.c:37` |
| L2FM | `l2f_mpsc_init()` `feature/l2/app/l2f_mpsc.c:3715` | `l2f_mpsc_sub_init()` `l2f_mpsc.c:3635` |
| BGP | publish in `bgp_dstore.c:846` | RT-2 rx `bgp_l2rib_recv_evpn_rt2()` `routing/bgp/src/bgp_l2rib.c:2242` |
| ADJMGR | publish in `infra/adjmgr/app/adjmgr_dstore.c:20` | — |

---

## 5. Debugging the bus

- **Dump a table live**: `mpsctl` (see `infra/pubsub/mpsctl/`) — compare what the
  producer *thinks* it published vs what consumers see. First triage question for any
  cross-daemon inconsistency: *is the object in the MPS table or not?*
  - Object in table, consumer state wrong → consumer-side bug.
  - Object missing → producer never published / withdrew it (e.g. the dup-MAC
    stale-local-route class of bugs: recovery republishes a frozen local MAC whose
    port is gone instead of withdrawing).
- **Producer/consumer stats objects**: `l2rib.producer.stats`, `l2rib.consumer.stats`,
  `l2rib.producer.totals.stats` — counters per peer table.
- **Restart semantics**: producer restart triggers mark-and-sweep; consumer restart
  triggers full table replay. If state diverges only after a daemon restart, suspect
  the replay/reconcile path, not steady-state logic.

---

*Next:* [01-l2rib.md](01-l2rib.md) — the biggest producer & consumer on this bus.
