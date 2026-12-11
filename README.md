OT Network Security PoC — IT/OT Segmentation & Conduit Enforcement

![Cisco Packet Tracer](https://img.shields.io/badge/Tool-Cisco_Packet_Tracer-blue)
![Framework](https://img.shields.io/badge/Framework-IEC_62443-green)
![Domain](https://img.shields.io/badge/Domain-OT%2FICS_Security-red)

A Cisco Packet Tracer lab that enforces an IEC 62443 Electronic Security Perimeter between a corporate LAN and a Purdue-aligned OT network using VLANs + extended ACLs. 

This project proves that network segmentation in OT is fundamentally a policy design problem, enforceable at the network layer to protect unpatchable industrial assets.

🎯 Key Result

> Before segmentation, an IT user could reach the HMI, and an engineering workstation could pivot to the operator console. After enforcing per-zone conduit policies, IT could no longer initiate into any OT zone, lateral movement inside OT was blocked, and the historian still replicated outbound to the corporate DB. Least privilege held at port level: the PLC web UI remained reachable from the HMI and from nowhere else.

![Annotated Topology](screenshots/01-topology-annotated.png)

🏗️ Architecture & Zones

The network is divided into five zones based on the Purdue Reference Model. The Electronic Security Perimeter (ESP) is enforced on a single router (`R2-OT-BOUNDARY`), which hosts all inter-VLAN routing and ACLs.

- Business (VLAN 1, L4/5): IT-USER and Corporate DB.
- Operations Data (VLAN 20, L3): Historian (polls PLC, replicates to DB).
- Supervisory (VLAN 30, L3): HMI (operator control).
- Engineering (VLAN 40, L3): EWS (PLC programming).
- Control (VLAN 50, L2): PLC (the protected asset).

🔐 Conduit Matrix

ACLs are applied inbound on the source zone's SVI. This dictates exactly what a zone is allowed to initiate. 

|  | Conduit | Source → Dest | Port | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| C1 | HMI → PLC | `.30.10 → .50.10` | TCP 502 | Modbus/TCP operator control |
| C2 | HMI → PLC | `.30.10 → .50.10` | TCP 80 | Vendor embedded web UI |
| C3 | Historian → PLC | `.20.10 → .50.10` | TCP 502 | Read-only polling |
| C4 | EWS → PLC | `.40.10 → .50.10` | TCP 102 | Engineering programming |
| C5 | Historian → DB | `.20.10 → .10.10.20` | TCP 1433 | Data replication (OT-initiated) |
| C6 | Return Traffic | — | established | Replies for C1–C5 only |
| — | Everything else | `any → any` | `any` | DENY + LOG |

Design Decision: The ACLs are applied on the zone SVIs rather than the IT/OT transit link. This is critical because the transit link only sees North-South (IT-to-OT) traffic. By placing the ACLs on the SVIs, we catch East-West (intra-OT) traffic, successfully blocking lateral movement between OT zones.

🧪 Test Results Summary

Testing was conducted by initiating traffic from specific endpoints and verifying the outcome against the ACL hit counters on R2.

| ID | Flow | Expected | Actual Result |
| :--- | :--- | :--- | :--- |
| T1/T2 | IT-USER → OT | DENY | DENY (17 matches on perimeter ACL) |
| T3/T4 | HMI → PLC :80 | PERMIT | PERMIT (6 matches on HMI-IN, 3 on PLC-IN) |
| T6 | EWS → PLC :22 | DENY | DENY (4 matches on EWS-IN) |
| T7/T9 | OT Lateral Movement | DENY | DENY (24 matches across SVIs) |
| T12 | IT-USER → Historian | DENY | DENY (17 matches on perimeter ACL) |

![ACL Hit Counters](screenshots/08-show-access-lists-hitcounts.png)


⚠️ Tooling Note (Packet Tracer Limitations)

Cisco Packet Tracer does not implement the IOS `log` keyword for ACLs, nor does it provide a native SIEM/syslog feed. Therefore, evidence of enforcement was gathered using two standard methods:
1. ACL Hit Counters: Using `show access-lists` on R2 to mathematically prove which rules were matched by permitted/denied traffic.
2. Endpoint Error Messages: Using standard Realtime mode (e.g., ping) to capture the immediate operational impact of the deny rules.
Complex PDU simulations were omitted in favour of ACL hit counters, which provide a clearer, cumulative audit trail.

📂 Repository Structure

```text
ot-security-poc-lab/
├── README.md
├── lab/ot-security-poc.pkt       The Packet Tracer file
├── configs/                      R1, R2, SW0, SW1 configurations
├── docs/
│   ├── report.md                 3-5 page technical report
│   └── conduit-matrix.md         Standalone policy design
├── tests/
│   ├── test-plan.md              T1-T12 test matrix
│   └── test-results.md           Actual results and evidence mapping
└── screenshots/                  10 deliverables (Topology, tests, hit counters)
