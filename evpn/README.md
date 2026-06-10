# EVPN Knowledge Base — Component Hierarchy

Code-anchored deep dives for the ArcOS EVPN stack. The conceptual overview lives in
[../evpn-architecture.md](../evpn-architecture.md) — start there for the mental model,
come here when you need to find the code, trace a flow, or debug.

All `file:line` references are against the **RT1** branch of `arrcus_sw`
(repo root: `/home/builder/Docker/v8.2.1A.P1/arrcus_sw`). Line numbers drift as the
branch moves; function names are the durable anchor — `grep -n "^<func_name>"` if a
line is stale.

---

## The hierarchy

```
                              evpn-architecture.md
                              (the 10,000-ft view)
                                      │
        ┌─────────────────────────────┼──────────────────────────────┐
        │                             │                              │
   COMPONENTS                    THE GLUE                          FLOWS
   (per-daemon docs)        00-dstore-message-bus.md         (end-to-end traces)
        │                   how daemons talk: MPS                    │
        │                   pubsub + dstore objects                  │
        │                                                            │
  ┌─────┴──────────────────────────────┐               ┌─────────────┴────────────┐
  │ 01-l2rib.md   — MAC brain          │               │ flow-01-local-mac-learn  │
  │ 02-l2fm.md    — services/ESI/DF    │               │ flow-02-remote-mac       │
  │ 03-bgp-evpn.md— route types, demux │               │ flow-03-mac-ip-irb       │
  │ 04-adjmgr.md  — ARP/ND feeder      │               │ flow-04-mobility-dup     │
  │ 05-ifmgr.md   — bridges/SVI/anycast│               │ flow-05-multihoming-df   │
  │ 06-rib-fib-dpal.md — southbound    │               └──────────────────────────┘
  └────────────────────────────────────┘
```

**How to use this:** components answer *"what does daemon X own and where is its code?"*;
flows answer *"a MAC moved / a route appeared — which daemons touched it, in what order?"*.
When debugging, find your symptom in a flow doc, then drill into the component doc for
the stage that misbehaved.

---

## Daemon ↔ directory map

| Daemon | Source root | Role (one line) | Doc |
|---|---|---|---|
| **L2RIB** | `layer2/l2rib/` | MAC/MAC-IP route table: best-path, mobility, dup-detect, aliasing | [01-l2rib.md](01-l2rib.md) |
| **L2FM** (`l2f_*`) | `feature/l2/` | EVPN service mgr: L2NI/EVI, ESI, DF election, VTEP tunnels, VPWS | [02-l2fm.md](02-l2fm.md) |
| **BGP** | `routing/bgp/` | EVPN NLRI encode/decode, RT import/export, demux RT-1..5 to clients | [03-bgp-evpn.md](03-bgp-evpn.md) |
| **ADJMGR** | `infra/adjmgr/` | Kernel ARP/ND listener → publishes IP↔MAC adjacencies | [04-adjmgr.md](04-adjmgr.md) |
| **IFMGR** | `infra/ifmgr/` | Linux bridges, SVIs, subifs, anycast gateway MAC | [05-ifmgr.md](05-ifmgr.md) |
| **RIB / FIB / DPAL** | `routing/rib/`, `forwarding/fib/`, `dpal/` | IP-VRF routes → resolved paths → kernel/ASIC programming | [06-rib-fib-dpal.md](06-rib-fib-dpal.md) |

---

## The wiring diagram (who talks to whom, over which dstore tables)

Every arrow below is an MPS pubsub table carrying dstore objects
(see [00-dstore-message-bus.md](00-dstore-message-bus.md) for the mechanism).

```
                            ┌──────────────────────┐
                            │   BGP  (routing/bgp) │◄────────── peers (spine RRs)
                            └──────────────────────┘
            l2rib.client.evpn.rt2  │ ▲   │ rt1/rt3/rt4          ▲
            (RT-2 MAC / MAC-IP)    │ │   │                      │ redist-req /
                                   ▼ │   ▼                      │ export APIs
   ┌────────────┐  adjmgr.ipv4.adjs ┌──────────────────┐  l2rib.client.evpn.rt3
   │  ADJMGR    │ ─────────────────►│      L2RIB       │◄──────────┐
   │(ARP/ND from│  adjmgr.ipv6.adjs │   (MAC brain)    │           │
   │  kernel)   │                   └──────────────────┘     ┌───────────┐
   └────────────┘                      │        │  ▲         │   L2FM    │
         ▲                  l2rib.macs │        │  │ l2f.l2ni│ (services │
         │ netlink                     │ l2rib. │  │ l2f.esi │  ESI, DF, │
         │ RTM_NEWNEIGH                │ macips │  └─────────│  tunnels) │
   ╔═════╧══════╗                      ▼        ▼            └───────────┘
   ║Linux kernel║◄──────────────┌──────────────────┐   netlink │   │ RT-3, RT-4
   ║ bridges/FDB║   netlink FDB │       DPAL       │  (vxlan if)   └──► to L2RIB/BGP
   ╚════════════╝               │ (common+plugins) │◄──────────┘
         ▲                      └──────────────────┘
         │ creates bridges/SVIs       ▲ fib.* tables
   ┌────────────┐               ┌──────────┐      ┌──────────┐
   │   IFMGR    │ ─ifmgr.if/───►│   FIB    │◄─────│   RIB    │◄── RT-5 / /32 host
   │            │  ifmgr.vlan   └──────────┘      └──────────┘    routes (IP-VRF)
   └────────────┘ (consumed by l2rib/l2fm too)
```

Key seams (each is a doc section):

| Seam | Table / object | Producer → Consumer | Code refs |
|---|---|---|---|
| RT-2 down | `l2rib.client.evpn.rt2` (ObjCode 53008) | BGP → L2RIB | [03-bgp-evpn.md](03-bgp-evpn.md), [01-l2rib.md](01-l2rib.md) |
| RT-1 down | `l2rib.client.evpn.rt1` (53018) | BGP → L2RIB | same |
| RT-3 down/up | `l2rib.client.evpn.rt3` (53012) | BGP ↔ L2RIB ← L2FM | [02-l2fm.md](02-l2fm.md) |
| Local MAC up | `bgp_evpn_export_rt2()` API path | L2RIB → BGP | [03-bgp-evpn.md](03-bgp-evpn.md) §3 |
| Best MAC down | `l2rib.mac` (53005) | L2RIB → DPAL | [01-l2rib.md](01-l2rib.md) §6 |
| MAC-IP down | `l2rib.macip` (53014) | L2RIB → DPAL/RIB | [01-l2rib.md](01-l2rib.md) §7 |
| ARP/ND up | `adjmgr.ipv4.adjs` / `v6` (1101/1888) | ADJMGR → L2RIB | [04-adjmgr.md](04-adjmgr.md) |
| Service cfg | `l2f.l2ni` (23009), `l2f.esi` (23011), `l2f.vni` (23089) | L2FM → L2RIB/DPAL | [02-l2fm.md](02-l2fm.md) §8 |
| DF state | `l2f.vp.df` (23013) | L2FM → dataplane | [02-l2fm.md](02-l2fm.md) §5 |

---

## Flow index (debugging entry points)

| Symptom / question | Flow doc |
|---|---|
| Local host's MAC not advertised; RT-2 missing on peers | [flows/flow-01-local-mac-learn.md](flows/flow-01-local-mac-learn.md) |
| Remote MAC known in BGP but not forwarding / not in FDB | [flows/flow-02-remote-mac.md](flows/flow-02-remote-mac.md) |
| MAC-IP / ARP suppression / IRB host-route (/32) issues | [flows/flow-03-mac-ip-irb.md](flows/flow-03-mac-ip-irb.md) |
| MAC flapping, duplicate-detected, frozen MAC, seq numbers | [flows/flow-04-mac-mobility-dup-detect.md](flows/flow-04-mac-mobility-dup-detect.md) |
| Multihoming: ESI, DF election, aliasing, split-horizon | [flows/flow-05-multihoming-esi-df.md](flows/flow-05-multihoming-esi-df.md) |

---

## Conventions used in these docs

- `file.c:NNN` = path relative to `arrcus_sw/`, line in RT1 working tree.
- "ObjCode NNNNN" = the dstore object code from its JSON schema — greppable in
  `*/dstore/objects/*.json` and visible in mpsctl dumps.
- Producer IDs, flags, and enums are quoted with their defining header.
- Each component doc ends with a **Debugging** section: traces, show commands, dump files.
