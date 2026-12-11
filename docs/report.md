IT/OT Segmentation and Conduit Enforcement Using VLANs and Extended ACLs

A Packet Tracer Proof of Concept Aligned to IEC 62443 Zones and Conduits

Author: Ibrahim Adedokun Oyinlola 

Date: 11/12/2026 

Tool: Cisco Packet Tracer 

Repo: https://github.com/cyb3ratom/ot-security-poc-lab.git



1\. Executive Summary

This project demonstrates the design and implementation of a Purdue-model-aligned Operational Technology (OT) network. The objective was to enforce an Electronic Security Perimeter (ESP) between an IT network and an OT network, and to implement strict zone-to-zone segmentation within the OT environment. Using Cisco Packet Tracer, a five-zone VLAN architecture was built. Deny-by-default extended ACLs were applied inbound on the zone SVIs to enforce least-privilege conduits. Testing proved that authorized traffic (e.g., HMI to PLC web UI) succeeded, while unauthorized lateral movement (e.g., EWS to HMI) was successfully blocked. This project proves that network segmentation in OT is fundamentally a policy design problem, enforceable at the network layer to protect unpatchable industrial assets.



2\. Scope and Objectives

In Scope:

\- Five-zone VLAN design (Business, Operations Data, Supervisory, Engineering, Control).

\- Single IT/OT enforcement point (R2) acting as the Electronic Security Perimeter.

\- Deny-by-default conduit ACLs applied on zone SVIs.

\- Port-level least privilege (e.g., permitting HTTP but denying SSH).

\- Auditable logging via ACL hit counters.



Out of Scope:

\- Stateful firewalling (Zone-Based Firewall).

\- Deep Packet Inspection (Modbus function-code filtering).

\- 802.1X Network Access Control (NAC).

\- Physical PLC hardware integration.



3\. Architecture

!\[Annotated Topology](../screenshots/01-topology-annotated.png)

The network is divided into five zones based on the Purdue Reference Model. 

\- Business (VLAN 1, L4/5): Contains the IT-USER and a Corporate DB.

\- Operations Data (VLAN 20, L3): Contains the Historian, which polls the PLC and replicates data to the DB.

\- Supervisory (VLAN 30, L3): Contains the HMI, used for operator control.

\- Engineering (VLAN 40, L3): Contains the EWS, used for PLC programming.

\- Control (VLAN 50, L2): Contains the PLC, the protected asset.

The perimeter is enforced on a single router (R2-OT-BOUNDARY), which hosts all inter-VLAN routing and ACLs. A single choke point ensures consistent policy enforcement and simplifies auditing.



4\. Implementation

The core of the implementation is the Conduit Matrix. ACLs are applied inbound on the source zone's SVI, meaning the ACL dictates exactly what that zone is allowed to initiate.

| Conduit | Source → Dest | Port | Purpose |

| :--- | :--- | :--- | :--- |

| C1 | HMI → PLC | TCP 502 | Modbus/TCP operator control |

| C2 | HMI → PLC | TCP 80 | Vendor embedded web UI |

| C3 | Historian → PLC | TCP 502 | Read-only polling |

| C4 | EWS → PLC | TCP 102 | Engineering programming |

| C5 | Historian → DB | TCP 1433 | Data replication (OT-initiated) |

| C6 | Return Traffic | established | Replies for C1–C5 only |

Design Decision: The ACLs are applied on the zone SVIs rather than the IT/OT transit link. This is critical because the transit link only sees North-South (IT-to-OT) traffic. By placing the ACLs on the SVIs, we catch East-West (intra-OT) traffic, successfully blocking lateral movement between OT zones. 

Tooling Note: Cisco Packet Tracer does not implement the IOS `log` keyword for ACLs. Therefore, enforcement is evidenced using `show access-lists` hit counters and Endpoint error messages, which provide a cumulative audit trail of dropped packets. 



5\. Test Results

Testing was conducted by initiating traffic from specific endpoints and verifying the outcome against the ACL hit counters on R2.

| ID | Flow | Expected | Actual Result | Evidence |

| :--- | :--- | :--- | :--- | :--- |

| T1/T2 | IT-USER → OT | DENY | DENY (17 matches on perimeter ACL) | `10-deny-it-to-hmi.png` |

| T3/T4 | HMI → PLC :80 | PERMIT | PERMIT (6 matches on HMI-IN, 3 on PLC-IN) | `07-permit-hmi-to-plc-webui.png` |

| T6 | EWS → PLC :22 | DENY | DENY (4 matches on EWS-IN) | `09-deny-ews-to-plc-22.png` |

| T7 | HMI → EWS (Lateral) | DENY | DENY (20 matches on HMI-IN) | `08-show-access-lists-hitcounts.png` |

| T9 | EWS → HMI (Lateral) | DENY | DENY (4 matches on EWS-IN) | `08-show-access-lists-hitcounts.png` |

| T12 | IT-USER → Historian | DENY | DENY (17 matches on perimeter ACL) | `08-show-access-lists-hitcounts.png` |

!\[ACL Hit Counters](../screenshots/08-show-access-lists-hitcounts.png)

Analysis: 

The results confirm that the Electronic Security Perimeter is effective. IT cannot initiate into any OT zone (T1/T2/T12). Furthermore, the lateral movement tests (T7, T9) prove that even if an attacker compromises the EWS, they cannot pivot to the HMI or the Historian. The Control Zone (PLC) shows zero unauthorized outbound traffic, confirming it operates purely as a responder.



6\. Findings and Recommendations

Findings:

1\. ESP Enforced: The IT/OT boundary successfully blocks all unauthorized inbound sessions.

2\. Port-Level Least Privilege: The HMI is allowed to reach the PLC on port 80 (web UI) but blocked on port 22 (SSH), proving that trust is granted to the service, not the host.

3\. Lateral Movement Blocked: Intra-OT segmentation prevents compromised engineering workstations from accessing operator consoles.

Recommendations for Production:

\- Replace stateless ACLs with a stateful firewall (e.g., Cisco Firepower or Zone-Based Firewall) to handle return traffic securely.

\- Implement 802.1X on the Engineering VLAN so that physical access to a switch port does not automatically grant network access.

\- Forward all ACL deny logs to a centralized SIEM for real-time alerting.



7\. Next Steps

Future iterations of this lab will focus on:

\- Implementing Dynamic ARP Inspection (DAI) on the OT VLANs.

\- Configuring a Zone-Based Firewall (ZBF) on R2.

\- Adding a second PLC to test inter-zone East-West traffic policies.

