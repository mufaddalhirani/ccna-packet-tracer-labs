# Verification Checklist

**Target environment:** Cisco Packet Tracer 9.0.1  
**Current state:** All items are `Not run`. Expected observations below are criteria, not results.

Record date, lab version, tester and a sanitized evidence reference for each item. Use `Pass`, `Fail` or `Not run`; include both positive and negative tests. Replace example hostnames and addresses only with values from the built lab plan.

| Area | Command or test | Expected observation | Evidence to retain | Status |
| --- | --- | --- | --- | --- |
| VLAN | `show vlan brief` on SW1/SW2 | VLANs 10, 20, 30 and unused 999 exist; ports match the plan. | Output from both switches. | Not run |
| Access ports | `show interfaces status` and `show interfaces switchport` | Endpoint ports are up in the correct access VLAN; unused ports are shut. | Port-status excerpts. | Not run |
| Trunk | `show interfaces trunk` | R1 and SW1-SW2 links trunk VLANs 10, 20 and 30 with native VLAN 999. | Trunk table from both ends. | Not run |
| Inter-VLAN routing | `show ip interface brief`; `show ip route`; ping across VLANs | R1 subinterfaces are up/up; connected routes exist; approved cross-VLAN tests succeed. | Route table and test log. | Not run |
| OSPF neighbor | `show ip ospf neighbor` | R1 and R2 reach `FULL` on `10.255.0.0/30`. | Neighbor table from both routers. | Not run |
| OSPF routes | `show ip route ospf`; `show ip ospf database` | Loopbacks and branch networks are advertised; R1 learns the default route. | OSPF route/database excerpts. | Not run |
| DHCP | PC `ipconfig /all`; services-server lease view | Each client receives the correct pool, mask, gateway, DNS and lease without a duplicate address. | Lease table and client summaries. | Not run |
| DNS | `nslookup www.lab.test 192.168.30.10` | The configured A record resolves to `192.168.30.10`. | Query output. | Not run |
| ACL | `show access-lists`; `show ip interface GigabitEthernet0/0.20` | ACL is bound inbound on R1's Guest subinterface and counters change during tests. | ACL and interface output. | Not run |
| ACL positive test | Guest `nslookup www.lab.test`; Staff ping printer | Guest DNS and permitted Staff traffic succeed. | Test log. | Not run |
| ACL negative test | Guest ping Staff PC and SW1 management | Routed Guest access to Staff and Management is blocked. | Test log and matching counters. | Not run |
| SSH | `show ip ssh`; `show running-config | section line vty` | SSH is enabled; VTY uses local authentication and accepts SSH only. | Sanitized configuration excerpts. | Not run |
| SSH login | Admin-PC `ssh -l labadmin 192.168.30.1` | Authorized lab user connects; no credential is recorded in evidence. | Login outcome only. | Not run |
| NAT translation | Staff HTTP request to WAN-SERVER; `show ip nat translations` | Inside address maps to R2's outside address with a translated port. | Translation table and test log. | Not run |
| NAT statistics | `show ip nat statistics`; `show ip route` | Hits increase; required inside/outside routes are present. | Statistics and route excerpts. | Not run |
| Persistence | `copy running-config startup-config`; save `.pkt` | Configuration is saved and the native file reopens after it has been built. | Save record and file version. | Not run |

## Evidence record

| Item | Lab/file version | Date | Tester | Actual observation | Evidence reference | Status |
| --- | --- | --- | --- | --- | --- | --- |
| `<area>` | `<version>` | `<date>` | `<name>` | `<fact>` | `<sanitized path>` | `<Pass/Fail/Not run>` |

## Completion gate

- [ ] Every applicable row has a real observed result.
- [ ] Positive and negative ACL tests are both documented.
- [ ] OSPF and NAT outputs come from the saved lab, not an assumed design.
- [ ] Any `Fail` has an owner, remediation and retest reference.
- [ ] Evidence contains no passwords, private keys or personal data.
- [ ] The `.pkt` file exists because the lab was actually built.
