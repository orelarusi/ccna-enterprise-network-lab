# Validation & Testing

Every control in this lab was verified against observed device output, not assumed from configuration.
Both **positive tests** (permitted traffic succeeds) and **negative tests** (denied traffic fails) were performed,
so that "it works" means enforcement was proven in both directions.

> Addressing below is private RFC 1918 lab addressing, retained because it explains the design.
> Passwords, keys and public addressing are omitted — see `SANITIZATION_NOTES.md`.

---

## Summary matrix

| # | Control | Verification method | Observed result |
|---|---|---|---|
| 1 | VLAN creation & port assignment | `show vlan brief` | VLANs present; access ports mapped to the correct VLAN |
| 2 | Access-port hardening | `show interfaces <if> switchport` | `Administrative Mode: static access` — dynamic negotiation disabled |
| 3 | Unused ports disabled | `show ip interface brief` | Unused ports `administratively down` |
| 4 | Port Security enabled | `show port-security interface <if>` | Active, violation mode `Restrict`, MAC learned via sticky |
| 5 | Port Security enforcement | Connected an unauthorised host | Violation counter incremented; foreign host blocked; port stayed up for the authorised server |
| 6 | Inter-VLAN routing (subinterfaces) | `show ip interface brief` | 802.1Q subinterfaces up/up |
| 7 | Intra-VLAN reachability | `ping` between two hosts in the same VLAN | Success — switched at Layer 2, no router involvement |
| 8 | Inter-VLAN reachability | `ping` from VLAN 10 host to VLAN 20 host | Success — routed via Router-on-a-Stick |
| 9 | DHCP allocation | `show ip dhcp binding` | MAC-to-IP bindings present from the configured pools |
| 10 | DNS resolution | `nslookup www.orel.com` from the endpoint | Query answered by the DNS server; correct A record returned |
| 11 | End-to-end web service | `ping` by IP, `ping` by name, HTTP browse | 0% loss; name resolved transparently; corporate page loaded |
| 12 | EtherChannel bundling | `show etherchannel summary` | LACP bundle formed and in use |
| 13 | STP root control | `show spanning-tree` | `This bridge is the root` on the intended switch; confirmed from the peer switch |
| 14 | HSRP roles | `show standby brief` | One router `Active`, peer `Standby`, VIP `10.10.10.254` |
| 15 | **HSRP failover (negative test)** | Failed the active router, re-ran `tracert` | Standby transitioned to `Active`; first hop moved from `10.10.10.1` to `10.10.10.2` with no client-side change |
| 16 | **ACL segmentation (negative test)** | `ping` between restricted user segments | **Denied** — traffic blocked as intended |
| 17 | **ACL selectivity** | ICMP vs HTTP/HTTPS to the server farm | ICMP denied, TCP/80 and TCP/443 permitted — proves the rule is selective, not a blanket block |
| 18 | ACL enforcement counters | `show access-lists` | Match counters incremented against live traffic |
| 19 | Management-plane hardening | SSH from permitted VLAN vs denied VLAN | SSH permitted only from the dedicated management VLAN; Telnet disabled |
| 20 | Centralized logging | Syslog server view | Device events received and recorded |

---

## Verification commands

### Layer 2 — segmentation and port hardening

```
show vlan brief
show interfaces fa0/2 switchport
show ip interface brief
show port-security interface fa0/1
show port-security address
```

<details>
<summary>Output — VLAN database and port assignment</summary>

```
[paste `show vlan brief` output here]
```
</details>

<details>
<summary>Output — access-port mode and Port Security violation counter</summary>

```
[paste `show interfaces fa0/2 switchport` output here]

[paste `show port-security interface fa0/1` output here — before and after the violation]
```
</details>

### Layer 3 — routing, DHCP and services

```
show ip interface brief
show ip route
show ip dhcp binding
show ip ospf neighbor
```

<details>
<summary>Output — subinterfaces, routing table, OSPF adjacency and DHCP bindings</summary>

```
[paste output here]
```
</details>

### Endpoint service validation

```
ping 172.19.0.20
nslookup www.orel.com
ping www.orel.com
```

<details>
<summary>Output — connectivity, name resolution and combined test</summary>

```
[paste ping / nslookup output here]
```
</details>

### High availability

```
show etherchannel summary
show spanning-tree
show standby brief
```

<details>
<summary>Output — EtherChannel, STP root election and HSRP state</summary>

```
[paste output from both switches and both routers here]
```
</details>

#### Failover test

| Stage | Command | Expected | Observed |
|---|---|---|---|
| Steady state | `show standby brief` on primary | `Active`, holds VIP | Confirmed |
| Steady state | `tracert` from client | First hop = primary router | Confirmed |
| Induced failure | Primary link/router down | Standby promotes automatically | Confirmed |
| After failover | `show standby brief` on secondary | `Active`, `local` under Active column | Confirmed |
| After failover | `tracert` from client | First hop = secondary router | Confirmed, no client reconfiguration |

<details>
<summary>Output — before and after failover</summary>

```
[paste both `show standby brief` outputs and both tracert results here]
```
</details>

### Access control and management plane

```
show access-lists
show running-config | include access-class
show ip ssh
```

<details>
<summary>Output — ACL definitions with hit counters</summary>

```
[paste `show access-lists` output here — the match counters are the evidence]
```
</details>

#### ACL test cases

| Source | Destination | Protocol | Expected | Result |
|---|---|---|---|---|
| User VLAN A | User VLAN B | ICMP | Deny | **Blocked** |
| User VLAN A | Server farm | ICMP | Deny | **Blocked** |
| User VLAN A | Server farm | TCP/80, TCP/443 | Permit | Allowed |
| Management VLAN | Network devices | SSH | Permit | Allowed |
| Non-management VLAN | Network devices | SSH | Deny | **Blocked** |

---

## Notes and limitations

- The environment is a simulated lab. Behaviour of hardware-specific features may differ on physical equipment.
- Configuration excerpts in `configs/` are representative and require adaptation before reuse.
- Credentials, keys and public addressing are intentionally absent.
