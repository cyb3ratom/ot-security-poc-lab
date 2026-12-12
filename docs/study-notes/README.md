Pre-Lab Research \& Engineering Notes


Before beginning the configuration phase of this project, I spent time studying the foundational frameworks that govern Operational Technology (OT) security. I wanted to ensure I understood the underlying theory, the Purdue Model, and the IEC 62443 framework.

I believe that to secure an OT network, one must first understand the physical processes, the Purdue reference model, and the definitions of Zones, Conduits, and the Electronic Security Perimeter (ESP).

I also used these pages to draft the network topology, map the R2 sub-interfaces to their respective VLANs, and plan the Conduit Matrix. Finally, I documented my engineering reflections and tooling limitations during the build.



1\. Frameworks \& Definitions

!\[Frameworks and Purdue Model](notes-01-frameworks-and-purdue-model.png)

Definitions of ICS vs. OT vs. IT.
The 6 levels of the Purdue Enterprise Reference Architecture (PERA).


2\. Definitions, ESP, and Lab Requirements

!\[Definitions and Requirements](notes-02-definitions-and-requirements.png)
How the ESP acts as the logical boundary between IT and OT.
Definitions of Zones, Conduits, and Enforcement Points.


3\. Drafting the Lab Topology \& Sub-interfaces

!\[Topology Diagram](notes-03-lab-topology-diagram.png)
Drafting the VLAN architecture (VLANs 1, 20, 30, 40, 50).
Mapping IP addresses and device roles before opening Packet Tracer.


4\. The Conduit Matrix \& The SVI Design Decision

!\[Conduit Matrix and SVI Design](notes-04-conduit-matrix-and-svi-design.png)
Mapping the authorized communication paths (Source, Destination, Protocol/Port).
The "Deny + Log" default policy.


5\. Tooling Limitations \& Next Steps

!\[Limitations and Next Steps](notes-05-tooling-limitations-and-next-steps.png)

