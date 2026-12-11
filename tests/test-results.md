OT Security PoC - Test Results

This document records the results of the traffic tests executed against the OT network to verify the enforcement of the Electronic Security Perimeter (ESP) and zone-to-zone conduits.



⚠️ Evidence Collection Note



Cisco Packet Tracer does not support the ACL `log` keyword, nor does it provide a native SIEM/syslog feed. Furthermore, Complex PDU simulation was omitted to maintain a clean workflow. 

Therefore, evidence of enforcement was gathered using two standard methods:



1\. ACL Hit Counters: Using `show access-lists` on R2 to mathematically prove which rules were matched by permitted/denied traffic.

2\. Endpoint Error Messages: Using standard Realtime mode (e.g., ping) to capture the immediate operational impact of the deny rules.

&nbsp;1. Baseline Tests (Pre-ACL)

Before applying the ACLs, the network was flat, and all zones could communicate freely.

\- `02-baseline-flat-network.png`: Proves IT-USER could successfully ping the HMI.

\- `03-baseline-lateral-movement.png`: Proves the EWS could successfully ping the HMI, demonstrating the risk of unmitigated lateral movement.



&nbsp;2. Test Matrix \& Results

The table below maps the designed tests to their actual outcomes. The "Evidence" column references the exact screenshot files stored in the `/screenshots` directory.

| ID | Source | Destination / Port | Expected | Actual Result | Evidence |

| :--- | :--- | :--- | :--- | :--- | :--- |

| T1/T2 | IT-USER | HMI / PLC | DENY | DENY (17 matches on `IT-OT-PERIMETER` deny line) | `10-deny-it-to-hmi.png` \& `08-show-access-lists-hitcounts.png` |

| T3/T4 | HMI | PLC :80 (Web UI) | PERMIT | PERMIT (6 matches on `HMI-IN`, 3 on `PLC-IN`) | `07-permit-hmi-to-plc-webui.png` \& `08-show-access-lists-hitcounts.png` |

| T6 | EWS | PLC :22 (SSH) | DENY | DENY (4 matches on `EWS-IN` deny line) | `09-deny-ews-to-plc-22.png` \& `08-show-access-lists-hitcounts.png` |

| T7 | HMI | EWS (Lateral) | DENY | DENY (20 matches on `HMI-IN` deny line) | `08-show-access-lists-hitcounts.png` |

| T9 | EWS | HMI (Lateral) | DENY | DENY (4 matches on `EWS-IN` deny line) | `08-show-access-lists-hitcounts.png` |

| T12 | IT-USER | HISTORIAN :1433 | DENY | DENY (Included in the 17 matches on `IT-OT-PERIMETER`) | `08-show-access-lists-hitcounts.png` |



&nbsp;3. Detailed Analysis of Hit Counters (`08-show-access-lists-hitcounts.png`)

The single most important piece of evidence in this lab is the `show access-lists` output on R2. Here is the breakdown of what those counters prove:

&nbsp;A. The Permitted Conduits (Operational Success)

\- `HMI-IN` line 20: `permit tcp host 10.30.30.10 host 10.50.50.10 eq www (6 matches)`

\- `PLC-IN` line 10: `permit tcp host 10.50.50.10 host 10.30.30.10 established (3 matches)`

\- Conclusion: This proves Conduit C2 works. The HMI opened a web browser to the PLC. The HMI sent 6 packets (handshake + GET), and the PLC replied with 3 packets. The traffic was routed successfully.

&nbsp;B. Port-Level Least Privilege (T6)

\- `EWS-IN` line 40: `deny ip any any (4 matches)`

\- Conclusion: While the EWS is permitted to talk to the PLC for programming, a ping to port 22 (SSH) generated 4 ICMP packets that were immediately dropped at the router. A trusted peer is not a trusted service.

&nbsp;C. Lateral Movement Blocked (The Headline Finding)

\- `HMI-IN` line 40 (20 matches) \& `EWS-IN` line 40 (4 matches) \& `HIST-IN` line 50 (4 matches)

\- Conclusion: This is the most critical security control demonstrated. An attacker on the EWS cannot pivot to the HMI. The HMI cannot reach the EWS. The Historian cannot reach the HMI. Intra-OT lateral movement is dead.

&nbsp;D. The Secure Perimeter

\- `IT-OT-PERIMETER` line 30: `deny ip any any (17 matches)`

\- Conclusion: The Business zone (IT-USER) attempted to initiate traffic (pings, web requests) into the OT zones. All 17 attempts were dropped at the boundary router. The Electronic Security Perimeter holds.

&nbsp;E. The Silent Sentinel (Control Zone)

\- `PLC-IN` line 70: `deny ip any any (0 matches)`

\- Conclusion: The PLC (Control Zone) made zero attempts to initiate unauthorized traffic. It only responds to established requests, perfectly simulating the behavior of a hardened, passive industrial controller.





