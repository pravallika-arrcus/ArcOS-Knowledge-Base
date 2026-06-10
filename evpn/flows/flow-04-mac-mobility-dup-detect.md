# Flow 04 — MAC mobility & duplicate-MAC detection

*The hardest EVPN flow to debug: seq numbers, freeze, recovery — and the recovery
corner cases that resurrect dead MACs.*

## A clean move (VM migrates leaf1 → leaf2)

```
leaf1 (old home)                          leaf2 (new home)
────────────────                          ────────────────
RT-2 mac, seq=N  ──fabric──►              host transmits locally
                                          │ kernel learn → L2RIB LOCAL route
                                          │ entry already has remote route seq=N
                                          ▼
                                          local wins w/ seq = N+1
                                          (mobility_cache.local_seq_num bump;
                                           remote_seq_num was the N reference)
                              ◄──fabric── RT-2 mac, seq=N+1  (MM ext-comm)
BGP precompare: higher seq wins
(bgp_evpn.c:7741-7750)
│
▼
L2RIB: remote(seq N+1) beats local(seq N)
→ withdraw own RT-2, repoint l2rib.mac
  egress to tunnel → leaf2
→ kernel/ASIC FDB flipped
```

Key state: `l2rib_mac_mobility_cache_t` (`layer2/l2rib/app/l2rib_private.h:1590`) —
`local_seq_num` increments on local relearn; `remote_seq_num` seeds the +1.
BGP carries it in the MAC-mobility ext-comm (encode
`routing/bgp/src/bgp_evpn.c:7109-7123`, decode `:7713`). Sticky MACs don't move:
precompare prefers static regardless of seq (`:7787-7815`).

## Duplicate detection (two hosts, one MAC — or a loop)

```
 move events for one MAC (local↔remote flips)
        │ each move: dup_ctx.move_count++,
        │ window anchored at dup_ctx.t0_monotonic
        ▼
 ┌─ move_count ≥ L2RIB_DUP_DETECT_MOVE_COUNT (5)            l2rib_private.h:844
 │  within L2RIB_DUP_DETECT_WINDOW (180 s)?                 l2rib_private.h:843
 │
 ▼ yes → DUPLICATE
 entry flags: L2RIB_MAC_LOCAL_DUPLICATE / _REMOTE_DUPLICATE
 l2ni.dup_mac_action: LOG | SHUTDOWN(port)     ┐ knobs arrive on l2f.l2ni
 l2ni.pkt_action:     FLOOD | DROP             ┘ (set by L2FM config)
 freeze: advertisement of further moves suppressed (skip_bgp_adv)
 l2rib.mac published with is_duplicate=true
        │
        │ timer wheel: L2RIB_TWHEEL_MSG_TYPE_DUP_FREEZE_RECOVERY
        │ after L2RIB_MAX_DUP_MAC_AUTO_RECOVERY_TIME (360 min)  l2rib_private.h:142
        ▼
 l2rib_mac_dup_mac_recover()                   l2rib_mac_entry.c:1533
   is_recovery_timer_expired = true
   → l2rib_mac_duplicate_recovery()   (l2rib_mac_route.c)
       republish to DPAL + BGP, clear dup state
```

Alternative recovery trigger: interface down —
`l2rib_mac_entry.c:1627` invokes recovery with `L2RIB_DUP_MAC_CLEAR_INTF_DOWN`
(uses `skip_bgp_adv` to keep BGP quiet during the cleanup).

## ⚠ The stale-local-route trap (ANPN-31098 / ANPN-31103)

Recovery's default action is **republish the frozen local MAC**. That is only valid
if the local attachment still exists. Two observed failure shapes:

| Trigger while frozen | What goes wrong on recovery |
|---|---|
| `interface shut` (ANPN-31098) | local route's port is gone, but recovery republishes the frozen LOCAL entry → ghost RT-2 / wrong egress |
| `l2ni unbind` (ANPN-31103) | table context gone/rebuilt; frozen local survives and gets republished |

INTF_DOWN handling does **not** cover these — the freeze holds the entry out of the
normal withdraw-on-port-down path. The correct recovery decision is:

```
on recovery (timer or trigger):
    if local attachment (port / l2ni binding) no longer valid:
        WITHDRAW  (delete local route, let remote/none win)
    else:
        republish
```

Where to look when debugging this class: `l2rib_mac_duplicate_recovery()` and the
`skip_bgp_adv` / `is_recovery_timer_expired` handling around
`l2rib_mac_entry.c:1533-1640`; verify against `l2rib_obj_port_t.up_state` and the
L2NI binding state.

## Debug checklist

1. **Counters**: per-L2NI `mobility_stats[]` (`l2rib_obj_l2ni_t`,
   [01-l2rib.md](../01-l2rib.md) §2) and `l2rib.l2ni.stats` via `mpsctl` — moves?
   dup hits? recoveries?
2. **Entry state**: dup flags, `move_count`, `total_move_count`,
   `local_ifindex_tree` (which local ports participated — two local ports flapping
   = local loop, local↔remote = real dup/move).
3. **Seq sanity**: local vs remote seq in entry vs what BGP shows (MM ext-comm).
   Seq reset after restart ⇒ checkpoint DB (`l2rib_checkpoint.c`).
4. **Both sides claim it with same seq?** → BGP tie-breaks on VTEP IP
   (`bgp_evpn.c:7771`) — classic genuine-duplicate signature.
5. **After recovery, ghost local MAC?** → the trap above: was port/l2ni valid at
   recovery time? Check txlist dump (`/var/log/arcos/l2rib_txlist_dump.txt`) for the
   republish-vs-withdraw decision sequence.

Related: [01-l2rib.md](../01-l2rib.md) §5 · [03-bgp-evpn.md](../03-bgp-evpn.md) §5.
