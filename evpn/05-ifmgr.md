# 50 — IFMGR: bridges, SVIs, anycast gateway MAC

`infra/ifmgr/` — turns interface/VLAN config into real Linux objects. For EVPN it
matters in four ways: it builds the **bridge** (the broadcast domain), the **SVI**
(the IRB L3 gateway interface), attaches **bridge ports/subifs**, and programs the
**anycast gateway MAC** into both kernel and DPAL.

```
   config (confd)
        │
        ▼
   ┌─────────┐   netlink    ╔═══════════════════════════════╗
   │  IFMGR  │ ───────────► ║ Linux: bridge vlanN + members ║
   │         │              ║        SVI (IRB) + anycast MAC║
   └─────────┘              ╚═══════════════════════════════╝
     │      │
     │      └── ds_dpal_vmac ──► DPAL (anycast MAC in hardware)
     └── ifmgr.if / ifmgr.vlan / ifmgr.l3.* ──► L2FM, L2RIB, RIB (state-of-record)
```

## 1. Bridge & SVI creation — `ifmgr_libnl.c`

| What | Fn | Where |
|---|---|---|
| Create bridge/SVI "vlan{id}" | `ifmgr_lnx_create_svi_if()` | `:2341` — `ks_nl_bridge_add()` `:2387`, mcast-snooping off `:2391`, system MAC `:2400` |
| Delete | `ifmgr_lnx_delete_svi_if()` | `:2408` |
| Attach member (tagged `eth.N` / untagged) | `ifmgr_lnx_add_svi_member()` | `:2417` — `ks_nl_link_master_set()` `:2431` |

Note: Linux **shares** the netdev for bridge and SVI — the bridge device *is* the
IRB interface; bridge state kept up for STP (`ifmgr_confd_plugin.c:2228` comment).
SVI type/autostate handling: `ifmgr_confd_plugin.c:2102-2120`, `:2253-2258`.

## 2. Subinterfaces — `ifmgr_subif.c`

`ifmgr_subif_lnx_create()` `:354` — veth pair (`:315`), per-subif bridge (`:322`),
master attachments (`:330`, `:334`), MTU/IPv6 housekeeping (`:319-328`).

## 3. Anycast gateway MAC — the distributed-GW instantiation

```
ifmgr_change_mac_addr()            ifmgr_utils.c:252
   ├─ SVI + anycast configured?  ifmgr_vlan_get_anycast_mac()  ifmgr_vlan.c:735
   ├─ SVI has IP addrs?  → use anycast MAC (:287), else system MAC (:291)
   ├─ kernel:  ks_nl_link_mac_set()           ifmgr_utils.c:301
   └─ DPAL:    ifmgr_send_ml_vmac_cfg()       ifmgr_ml.c:390
                 → ds_dpal_vmac obj (:407) → ml_dpal_vmac_tbl_pack_and_send (:412)
```

Anycast MAC is stored per-VLAN (`ifmgr_vlan_set_vlan_info()` `ifmgr_vlan.c:648`,
fields `:683-693`) and re-applied when SVI IPs change (`:729-730`). The same MAC is
also surfaced to the EVPN control plane via L2FM's `l2f.l2ni.anycast_gw_mac`
([02-l2fm.md](02-l2fm.md) §2) and advertised with the Default-GW ext-comm when
applicable ([03-bgp-evpn.md](03-bgp-evpn.md) §4).

## 4. Objects ifmgr produces (consumed by L2FM/L2RIB/RIB)

| Object | Code | EVPN relevance |
|---|---|---|
| `ifmgr.if` | 2207 | admin/link state — drives ESI oper-up, MAC flush on down |
| `ifmgr.vlan` | 2209 | tagged/untagged membership — L2NI domain composition |
| `ifmgr.l3.*`, `ifmgr.l3.ipv4addr/ipv6addr` | — | SVI addresses — gates anycast MAC use, IRB routes |
| L3 route/addr publishes | `ifmgr_l3_mgmt.c:167+` | RIB inputs |

## 5. Debugging

| Symptom | Look at |
|---|---|
| Anycast MAC not on SVI in kernel | `ip link show vlanN` — decision logic `ifmgr_utils.c:268-293` (SVI without IPs keeps system MAC!) |
| Anycast MAC in kernel, not in HW | `ds_dpal_vmac` via `mpsctl`; `ifmgr_send_ml_vmac_cfg` `ifmgr_ml.c:390` |
| Bridge member missing | `bridge link`; `ifmgr_lnx_add_svi_member()` `:2417` tagged-vs-untagged naming |
| L2FM/L2RIB ignoring an interface | `ifmgr.if` object state vs reality |
