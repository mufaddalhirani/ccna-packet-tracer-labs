# CCNA Packet Tracer Labs

**Owner:** Mufaddal Hirani, final-year BSc IT student  
**Target environment:** Cisco Packet Tracer 9.0.1  
**Status:** Scaffold ready — Packet Tracer execution pending

## Learning objectives

- Build and verify Layer 2 VLANs, access ports and 802.1Q trunks.
- Implement router-on-a-stick inter-VLAN routing and DHCP relay.
- Apply ACLs to isolate Guest traffic while preserving required services.
- Configure single-area OSPF between two routers.
- Configure NAT overload on a simulated WAN edge.
- Verify routing, DHCP, DNS, ACL behaviour and SSH with command evidence.

## Planned labs

| Lab | Scope | Guide |
| --- | --- | --- |
| 01 | VLANs, trunks, router-on-a-stick, DHCP relay and ACL isolation | [Open guide](labs/01-vlan-inter-vlan/README.md) |
| 02 | OSPF, NAT overload and SSH management checks | [Open guide](labs/02-ospf-nat/README.md) |

The shared address and port plan is in [docs/addressing-table.csv](docs/addressing-table.csv). The logical design is in [docs/topology.md](docs/topology.md).

## Evidence requirements

A lab may be marked complete only after it has been built and verified in Packet Tracer 9.0.1. For each lab, retain:

- The native `.pkt` file saved after the final working configuration.
- A short build note identifying devices, interfaces and any deviations from the plan.
- Sanitized command output for required positive and negative tests.
- Dated screenshots only when they add evidence not available in text.
- The completed verification checklist with `Pass`, `Fail` or `Not run` and observed values.
- Limitations of the simulator and any unresolved failures.

Do not invent outputs, timestamps or screenshots. Redact credentials, personal data and unnecessary interface details from public evidence.

## Safety and scope

These are isolated learning labs, not production change instructions. Use only RFC1918 lab addressing, throwaway lab accounts and simulated services. Never reuse real passwords or copy production configurations.

`.pkt` files will be added only after they are built in Packet Tracer. No `.pkt` file is currently included, and no lab has been executed or completed.

## Repository structure

```text
ccna-packet-tracer-labs/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── topology.md
│   ├── addressing-table.csv
│   └── verification-checklist.md
└── labs/
    ├── 01-vlan-inter-vlan/
    │   └── README.md
    └── 02-ospf-nat/
        └── README.md
```

## License

MIT License. See [LICENSE](LICENSE).
