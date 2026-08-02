# CCNA Enterprise Network Lab

Design, implementation and validation of a segmented, redundant enterprise network — built as a portfolio project and documented end to end.

![Architecture](docs/architecture.png)

## Overview

The network is divided into three logical zones — a user zone, a server farm and a high-availability zone — connected through an OSPF backbone. The design goal was not only to make traffic flow, but to prove that access restrictions are actually enforced and that the network survives the loss of a link or a router.

Every control was verified against device output. Both permitted and denied traffic were tested, so "working" means enforcement was demonstrated in both directions.

**→ [Validation results and test cases](VALIDATION.md)** — the evidence behind everything below.

## What was built

**Segmentation and access layer**
VLAN separation with 802.1Q trunking, Router-on-a-Stick inter-VLAN routing, DHCP pools per segment, Port Security with sticky MAC learning, and administrative shutdown of unused ports.

**Core and routing**
OSPF in the backbone with static routing into the high-availability zone, NAT/PAT for outbound access, and controlled service publishing inbound.

**Server farm**
DNS, web and centralized Syslog services on static addressing, with physical port hardening.

**High availability**
LACP EtherChannel for link redundancy, Spanning Tree root bridge control, and HSRP virtual gateway failover — tested by inducing a failure and confirming transparent recovery.

**Security controls**
Extended ACLs preventing lateral movement between user segments and restricting server-farm access to required services only. Management plane locked to SSH from a dedicated VLAN.

**Wireless**
WLC-managed network with a lightweight access point mapped to the user VLAN.

## Repository contents

| Path | Contents |
|---|---|
| [`VALIDATION.md`](VALIDATION.md) | Test matrix, verification commands and results |
| [`docs/CCNA_Enterprise_Network_Lab_Clean.pdf`](docs/CCNA_Enterprise_Network_Lab_Clean.pdf) | Full report (Hebrew) — opens in browser |
| `docs/CCNA_Enterprise_Network_Lab_Clean.docx` | Same report, editable format |
| `docs/architecture.png` | Architecture diagram |
| `configs/` | Representative Cisco IOS configuration excerpts |
| [`SANITIZATION_NOTES.md`](SANITIZATION_NOTES.md) | What was removed or replaced before publishing |

## Notes

Lab project. Credentials, keys and public addressing have been removed — private lab addressing is retained because it explains the design. Configuration excerpts are representative and require adaptation before reuse.
