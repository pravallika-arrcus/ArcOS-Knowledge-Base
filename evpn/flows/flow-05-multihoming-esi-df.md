# Flow 05 — Multihoming: ESI, DF election, aliasing, split-horizon

*A host (usually a LAG) dual-homed to PE1+PE2. Four protocol mechanisms make it
safe and load-balanced — each lives in a different daemon.*

```
                    spine/RR fabric
                   ╱        │        ╲
            RT-4 (ES)   RT-1 (AD)   RT-2 (MAC, esi=X)
                 ╱          │          ╲
        ┌───────────┐               ┌───────────┐
        │    PE1    │═══ ESI X ═════│    PE2    │     remote leaf PE3:
        │  (DF?)    │   (the LAG)   │  (BDF)    │     MAC → NHID{PE1,PE2} = ALIASING
        └───────────┘               └───────────┘
              ╲                       ╱
               ╲ ──── host LAG ──── ╱
```

| Mechanism | Question it answers | Owner |
|---|---|---|
| RT-4 + DF election | who floods BUM *toward* the host? | **L2FM** |
| RT-1 (EAD per-ES/EVI) | which PEs can reach ESI X? (aliasing + fast withdraw) | **BGP/L2RIB** |
| ESI-label / SHG | don't echo BUM back to the ES it came from | **BGP ext-comm + L2RIB SHG + DPAL** |
| RT-2 with ESI | MAC reachable via the ES, not a single PE | **L2RIB** |

## 1. ES comes up (PE1/PE2)

1. ESI configured on the LAG → L2FM ESI DB (`l2f_esi_db_init` from
   `feature/l2/app/l2f_main.c:271`; bond membership `l2f_bond_member_add()`
   `l2f_bond.c:37`).
2. L2FM publishes `l2f.esi` (23011: ifindex, oper_up, member L2NIs) and
   `l2f.esi.evi` (23012) → consumed by L2RIB (`l2rib_esi_handler()`
   `layer2/l2rib/app/l2rib_esi.c:1627`) and by BGP for origination.
3. BGP advertises **RT-4** (`bgp_evpn_export_rt4()` `routing/bgp/src/bgp_evpn.c:4092`)
   with the **ES-Import RT** (last 6B of ESI, `bgp_evpn.h:241`) so only PEs on the
   same ES import it, and **RT-1** per-ES/per-EVI (`bgp_evpn_export_rt1_es()`
   `:2352`, `_evi()` `:2653`) with the **ESI-label ext-comm**
   (`bgp_evpn_form_esi_label_extcomm()` `:6697`) for split-horizon.

## 2. DF election (PE1 vs PE2) — in L2FM

```
RT-4 from peer ──► l2f_mpsc_evpn_rt4_tbl_rx_cb()   feature/l2/app/l2f_mpsc.c:3019
                   l2f_update_evpn_rt4()           l2f_esi.c:2752
                          │ (delay timer l2f_esi.c:756 — anti-flap)
                          ▼
                   l2f_esi_run_df_election()       l2f_esi.c:637
                   sort all router-IPs (self + peers)  :486/:84
                   → lowest wins (per vlan/position)
                          ▼
                   l2f.vp.df (23013) per (vlan, ifindex, vni)
                   → non-DF blocks BUM from core toward the ES
```

Peer withdraw (`l2f_delete_evpn_rt4()` `l2f_esi.c:2791`) re-elects — that's the
failover for BUM duty.

## 3. Aliasing (remote leaf PE3) — in L2RIB

```
RT-1 paths ──► l2rib.client.evpn.rt1 (53018) ──► l2rib_obj_evi_esi_t paths
RT-2 (mac, esi=X) ──► mac route with esi_valid
        │
        ▼
paths(EVI,ESI) ∩ paths(ESI) → resolved set → NHID   (l2rib_nhid.c:327)
        │
        ▼
l2rib.mac: dep_type=nhid, egress_id=NHID  → DPAL/FIB ECMP over {tunnel PE1, tunnel PE2}
```

Even if the MAC was only ever advertised by PE1, traffic ECMPs to both — that's
aliasing. **Fast withdraw**: PE failure pulls its RT-1, shrinking the path set for
*all* MACs on the ES at once (one NHID change, mass repoint — NHIDs are immutable,
membership change ⇒ new NHID ⇒ republish; [01-l2rib.md](../01-l2rib.md) §8).

## 4. Split-horizon

BUM from the core carrying the ES's split-horizon context (VXLAN: local-bias /
SHG; MPLS: ESI label from the RT-1 ext-comm) must not be flooded back onto the ES.
L2RIB tracks SHG path lists on `l2rib_obj_esi_t` (`shg_add_paths`/`shg_del_paths`);
dataplane objects: `bcm.evpn.shg.esi` (`dstore/objects/dpal/`).

## Debug checklist

| Symptom | Walk |
|---|---|
| BUM duplicated to host / BUM blackhole | both PEs see each other's RT-4? (ES-Import RT match) → same sorted candidate list? → `mpsctl l2f.vp.df` exactly one DF per (vlan, ES)? → remember DF delay timer before declaring it broken |
| No load-balance to dual-homed host | PE3: RT-1 present from both PEs? `l2rib.client.evpn.rt1` → EVI-ESI∩ESI intersection non-empty? → `l2rib.mac` egress is an NHID (not single tunnel)? |
| Traffic echoes back to host (loop) | SHG/ESI-label: RT-1 ESI-label ext-comm present? `bcm.evpn.shg.esi` programmed? |
| Slow failover on PE death | RT-1 withdraw seen? NHID shrank? (vs per-MAC RT-2 withdrawals — those are the slow path) |

Related: [02-l2fm.md](../02-l2fm.md) §5 · [01-l2rib.md](../01-l2rib.md) §8 ·
[03-bgp-evpn.md](../03-bgp-evpn.md) §3-4.
