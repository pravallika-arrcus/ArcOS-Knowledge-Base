# EVPN Software Architecture

The EVPN control-plane software stack — the daemons/processes inside the box and
who does what. Best understood as a **pipeline with two directions of flow**
rather than a flat list of components.

---

## The big picture: three layers, two directions

Every component falls into one of three layers, and data flows **two ways**:

```
                  ┌─────────────────────────────────────────────┐
   CONFIG/PLUMBING │  IFMGR        (bridges, SVIs, anycast MAC)   │
                  └─────────────────────────────────────────────┘
                  ┌─────────────────────────────────────────────┐
   CONTROL PLANE   │  BGP  ◄──peers──►                            │
   (the "brains")  │  L2FM (EVPN service: ESI, DF, tunnels)       │
                  │  L2RIB (MAC brain)   RIB (IP route brain)    │
                  │  ADJMGR (ARP/ND learning)                    │
                  └─────────────────────────────────────────────┘
                  ┌─────────────────────────────────────────────┐
   FORWARDING      │  FIB → DPAL → Linux kernel / hardware        │
                  └─────────────────────────────────────────────┘

   ▲ NORTHBOUND (learn local → advertise)   ▼ SOUTHBOUND (receive route → program HW)
```

- **Northbound:** a local host appears → learn it → tell BGP → advertise to peers.
- **Southbound:** BGP receives a remote route → pick best, resolve it → push down to hardware.

Almost every component is just a stage in one or both of those flows.

---

## The components, grouped by job

### Group 1 — The "brains" (control plane decision-makers)

**BGP — the messenger.** Exchanges EVPN routes with peers. Its key architectural
job is **demultiplexing by route type** — sorting incoming EVPN routes to the
right brain:

- RT-2 (MAC, MAC-IP) → **L2RIB**
- RT-5 (IP prefix) → **RIB**
- RT-1, RT-3, RT-4 (ESI/AD/multicast) → **L2FM / L2RIB**

Think of BGP as the mailroom: it doesn't decide anything about MACs, it just
routes each envelope to the correct department.

**L2RIB — the MAC brain (the L2 equivalent of the RIB).** Owns all **RT-2 MAC
and MAC-IP** state and makes the hard L2 decisions:

- **Best-route selection** among multiple advertisements of the same MAC (e.g.
  the dual-spine copies — picking BEST_PATH).
- **Duplicate-MAC detection & MAC mobility** — the MAC-mobility sequence number
  lives here.
- **MAC-IP location resolution** — for a MAC-IP route it figures out "where does
  this MAC actually live?" and feeds the IP half to **RIB/FIB** (the IRB host-route /32).
- **ESI MAC aliasing** — consumes RT-1 to load-balance to a multihomed host
  across multiple leaves.
- Publishes finished MAC entries down to **DPAL** for programming.

**L2FM — the EVPN service manager.** Owns the *service/segment* layer rather
than individual MACs:

- Consumes the **L2NI** config — "L2NI" = L2 Network Instance = the **MAC-VRF / EVI**.
- **Creates the tunnels** (the VTEP/overlay tunnels in Linux).
- **Manages ESIs and performs DF election** — the multihoming control logic
  (which leaf is the Designated Forwarder for a segment).
- Handles **VPWS** (RT-1-based point-to-point, the E-Line service).

Rough split to remember: **L2FM = services, segments, tunnels, DF election**
(the infrastructure); **L2RIB = individual MAC/MAC-IP routes** (the endpoints).
One builds the roads and decides who forwards; the other tracks who lives where.

**RIB — the IP route brain.** The classic Layer-3 routing table for the
**IP-VRF** side. Takes IP routes (including the /32 host routes L2RIB resolved,
and RT-5 prefixes), redistributes them, and sends them to FIB. Also passes the
**EVPN tunnels** down toward FIB so routed traffic knows how to get encapsulated.

**ADJMGR — the ARP/ND learner.** Watches the kernel for dynamic **ARP/ND**
entries (a host replying to ARP) and publishes them to **L2RIB**. The bridge
between "a host spoke on the wire" and "we now know its IP↔MAC binding." When a
**ping** causes the MAC-IP RT-2 to appear, the chain is: host ARPs → kernel
learns it → **ADJMGR** picks it up → feeds L2RIB → L2RIB originates the MAC-IP
route → BGP advertises it.

### Group 2 — The plumbing (config → kernel objects)

**IFMGR — the interface/plumbing builder.** Turns config into actual
Linux/forwarding objects:

- Creates **Linux bridges** for VLANs (each bridge ≈ a MAC-VRF's broadcast domain).
- Creates/attaches **subinterfaces** to the bridge (the access ports).
- Creates **SVIs** (the IRB interfaces — the L3 gateway interface for a subnet).
- **Configures the anycast gateway MAC** in the kernel and pushes it to DPAL for
  hardware — how the distributed/anycast gateway gets instantiated.
- Handles static neighbor config.

IFMGR makes the abstract "MAC-VRF + IRB + anycast GW" into real bridges and
interfaces the box can forward on.

### Group 3 — The forwarding pipeline (control → silicon)

**FIB — the compiled forwarding table.** Takes the *resolved* routes from RIB
(next-hop fully worked out — "to reach X, use tunnel Y to next-hop Z") and the
EVPN tunnels, and hands them to DPAL. RIB *decides*; FIB is the
*forwarding-ready* version.

**DPAL — Data Plane Abstraction Layer.** The translator between the OS-neutral
control plane and the actual datapath. **Programs the hardware** (the ASIC) and
**programs MAC/IP routes into the kernel**. The single choke point where software
state becomes forwarding state — which is why both L2RIB (MACs) and FIB (IP
routes) ultimately publish *to DPAL*.

**Linux kernel — the software datapath (slow path).** Does software L2/L3
forwarding for whatever isn't (or can't be) offloaded to hardware. The ASIC is
the fast path; the kernel is the fallback/punt path.

---

## Trace it: a ping, through the actual software

**Northbound** — a local host appears (e.g. triggered by a ping):

```
1. Host sends ARP/ICMP on its port
2. Linux kernel learns source MAC on the bridge; learns ARP entry
3. ADJMGR  sees the new ARP/ND  ──► publishes IP↔MAC to L2RIB
4. L2RIB   now has MAC + MAC-IP ──► originates RT-2 (MAC-only) and RT-2 (MAC-IP)
5. BGP     takes those routes    ──► advertises to spine RRs
   (this is the rib-out neighbor-count 2 / [44,55] seen in the BGP output)
```

**Southbound** — the remote leaf receives that route:

```
1. BGP receives the RT-2 from the spine (two copies, via 44 and 55)
2. BGP (mailroom) ──► hands RT-2 to L2RIB
3. L2RIB  picks BEST_PATH, checks for duplicate/mobility,
          resolves the MAC's location (next-hop = l1, label 2001)
4. L2RIB  ──► publishes the MAC to DPAL
   L2RIB  ──► (for the MAC-IP /32) feeds RIB/FIB for the IP-VRF
5. DPAL   programs the ASIC + kernel
6. Hardware can now forward to the MAC via the tunnel to l1
```

---

## Concept → component map

| Concept | Component that does it |
|---|---|
| RT-2 best-path / dup detection / **MAC mobility** | **L2RIB** |
| **DF election**, ESI management, tunnel creation | **L2FM** |
| ESI **aliasing** (multihoming load-balance) | **L2RIB** (consuming RT-1) |
| **Anycast gateway** MAC instantiation | **IFMGR** |
| IRB **SVI** creation | **IFMGR** |
| ARP **suppression** source (IP↔MAC learning) | **ADJMGR** → L2RIB |
| IP-VRF routes (RT-5, /32 host routes) | **RIB → FIB** |
| Pushing it all to silicon | **DPAL** |
| MAC-VRF = "L2NI", EVI config | **L2FM** consumes it |

---

## The one-sentence mental model

> **BGP** sorts EVPN routes by type → **L2RIB** is the MAC brain (best-path,
> mobility, aliasing) and **L2FM** is the service/segment brain (EVI, ESI, DF,
> tunnels); **RIB/FIB** handle the IP-VRF side; **ADJMGR** feeds local ARP in and
> **IFMGR** builds the bridges/SVIs/anycast-MAC; everything funnels through
> **DPAL** into the kernel/ASIC.
