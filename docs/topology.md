# CCNA Lab Topology

**Target environment:** Cisco Packet Tracer 9.0.1  
**Status:** Planned topology; no `.pkt` file has been built.

## Logical topology

```mermaid
flowchart LR
    S1["Staff-PC1"] --> SW1["SW1<br/>Staff / Guest / Management"]
    S2["Staff-PC2"] --> SW1
    G1["Guest-PC1"] --> SW1
    P["Printer<br/>Staff VLAN"] --> SW1
    SV["DHCP + DNS server<br/>Management VLAN"] --> SW1
    AD["Admin-PC<br/>Management VLAN"] --> SW1

    S3["Staff-PC3"] --> SW2["SW2<br/>Staff / Guest / Management"]
    G2["Guest-PC2"] --> SW2

    SW1 -->|"802.1Q trunk"| R1["R1<br/>Router-on-a-stick<br/>DHCP relay"]
    SW2 -->|"802.1Q trunk"| SW1
    R1 -->|"OSPF transit"| R2["R2<br/>OSPF + NAT edge"]
    R2 -->|"NAT outside"| WAN["Simulated WAN server<br/>HTTP test endpoint"]
```

## Segmentation and services

| Segment | VLAN | Example subnet | Purpose |
| --- | --- | --- | --- |
| Staff | 10 | `192.168.10.0/24` | Staff PCs and printer. |
| Guest | 20 | `192.168.20.0/24` | Guest clients isolated from Staff and Management. |
| Management/Services | 30 | `192.168.30.0/24` | Switch management, admin PC, DHCP and DNS. |
| Unused native VLAN | 999 | No SVI or hosts | Explicit unused native VLAN on trunks. |
| Router transit | Not assigned | `10.255.0.0/30` | OSPF link between R1 and R2. |
| Simulated WAN | Not assigned | `172.31.255.0/30` | Private lab link used to demonstrate NAT. |

All ranges are RFC1918 examples, not production assignments.

## Layer responsibilities

- **SW1 and SW2:** provide access ports, extend VLANs over trunks and expose only a management SVI in VLAN 30.
- **R1:** terminates VLAN subinterfaces, routes between VLANs and forwards DHCP broadcasts to the services server.
- **Services server:** supplies Staff and Guest DHCP pools and an internal DNS A record for `www.lab.test`.
- **R2:** forms an OSPF adjacency with R1 and applies NAT overload to traffic leaving the simulated WAN interface.
- **Admin-PC:** provides a Management VLAN source for DNS and SSH verification.
- **Printer:** demonstrates that Staff services remain reachable while Guest isolation is enforced.

## Failure points to investigate

| Symptom | Likely layers to check |
| --- | --- |
| Access port cannot obtain an address | Port VLAN, link state, DHCP pool, helper address and ACL. |
| Trunk does not carry a VLAN | Allowed VLAN list, native VLAN mismatch, encapsulation and port mode. |
| Inter-VLAN ping fails | Subinterface state, encapsulation, gateway, route and ACL. |
| Guest can reach Staff | ACL definition, direction, matching subnet and R1 subinterface binding. |
| OSPF adjacency is stuck | Interface state, subnet, area, router ID and passive-interface settings. |
| Internal test works but NAT test fails | Inside/outside labels, route to WAN, NAT ACL and default route. |
| DNS or SSH fails | Service state, host address, DNS record, domain name, keys and VTY policy. |

Use [addressing-table.csv](addressing-table.csv) as the reference plan. Record every as-built deviation rather than silently changing the design.
