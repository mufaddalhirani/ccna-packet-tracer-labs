# Lab 02 — OSPF and NAT

**Target:** Cisco Packet Tracer 9.0.1  
**Status:** Instructions only; not built or executed.

## Objectives

Build a two-router OSPF adjacency, advertise branch networks, configure a simulated default route and NAT overload, then verify routing, translation and SSH management.

## 1. Extend the topology

Start from a copy of Lab 01 if it has been built; otherwise build the shared plan first. Add:

- R2, a Cisco 2911 router.
- `WAN-SERVER`, a server used only as an HTTP test endpoint.
- R1 `G0/1` to R2 `G0/0`.
- R2 `G0/1` to `WAN-SERVER G0/0`.

Use the transit and WAN addresses in [docs/addressing-table.csv](../../docs/addressing-table.csv).

## 2. Configure interfaces and loopbacks

R1:

```text
configure terminal
hostname R1
interface GigabitEthernet0/1
 ip address 10.255.0.1 255.255.255.252
 no shutdown
exit
interface Loopback0
 ip address 10.255.255.1 255.255.255.255
exit
end
```

R2:

```text
configure terminal
hostname R2
interface GigabitEthernet0/0
 ip address 10.255.0.2 255.255.255.252
 no shutdown
exit
interface Loopback0
 ip address 10.255.255.2 255.255.255.255
exit
interface GigabitEthernet0/1
 ip address 172.31.255.1 255.255.255.252
 no shutdown
exit
end
```

On `WAN-SERVER`, configure `172.31.255.2/30`, gateway `172.31.255.1`, and enable the HTTP service.

## 3. Configure single-area OSPF

R1:

```text
configure terminal
router ospf 1
 router-id 10.255.255.1
 network 10.255.0.0 0.0.0.255 area 0
 network 10.255.255.1 0.0.0.0 area 0
 network 192.168.10.0 0.0.0.255 area 0
 network 192.168.20.0 0.0.0.255 area 0
 network 192.168.30.0 0.0.0.255 area 0
 passive-interface default
 no passive-interface GigabitEthernet0/1
exit
end
```

R2:

```text
configure terminal
ip route 0.0.0.0 0.0.0.0 172.31.255.2
router ospf 1
 router-id 10.255.255.2
 network 10.255.0.0 0.0.0.255 area 0
 network 10.255.255.2 0.0.0.0 area 0
 default-information originate
exit
end
```

R2 advertises the simulated default route into OSPF. Do not advertise the WAN-connected subnet as an internal OSPF network.

## 4. Configure NAT overload

```text
configure terminal
interface GigabitEthernet0/0
 ip nat inside
exit
interface GigabitEthernet0/1
 ip nat outside
exit
ip access-list standard BRANCH-NAT
 permit 192.168.10.0 0.0.0.255
 permit 192.168.20.0 0.0.0.255
 permit 192.168.30.0 0.0.0.255
exit
ip nat inside source list BRANCH-NAT interface GigabitEthernet0/1 overload
end
```

Only R2 performs NAT. R1 reaches R2 over the OSPF transit link and learns the default route.

## 5. Configure SSH management on R1

Use a throwaway lab credential and replace the placeholder locally. Never publish it or reuse a real password.

```text
configure terminal
ip domain-name lab.example
ip ssh version 2
username labadmin privilege 15 secret <LAB_SECRET>
crypto key generate rsa
line vty 0 4
 login local
 transport input ssh
exit
end
```

Choose a key size supported by Packet Tracer when prompted. Confirm SSH is enabled before testing.

## 6. Verify routing, NAT and management

Record real output; the table states expected behaviour, not observed results.

| Test | Expected evidence |
| --- | --- |
| `show ip ospf neighbor` on both routers | Neighbor reaches `FULL` on the transit interfaces. |
| `show ip route ospf` on R1 | Connected branch networks and an OSPF default route appear. |
| R2 ping `10.255.255.1` and `192.168.10.1` | Loopback and branch gateway are reachable. |
| Staff PC `ping 172.31.255.2` | Simulated WAN endpoint is reachable through the default route. |
| Staff PC HTTP request to `172.31.255.2` | WAN-SERVER responds. |
| `show ip nat translations` on R2 | Inside address maps to `172.31.255.1` with a port. |
| `show ip nat statistics` | Hits increase during the test and no relevant misses remain. |
| Admin-PC `nslookup www.lab.test` | Internal DNS record resolves to `192.168.30.10`. |
| Admin-PC `ssh -l labadmin 192.168.30.1` | SSH authentication succeeds with the local lab credential. |
| `show ip ssh` and `show running-config | section line vty` | SSH is enabled and VTY lines accept only SSH/local login. |

## 7. Save and document

1. Run the applicable checks in [docs/verification-checklist.md](../../docs/verification-checklist.md).
2. Save startup configurations on both routers and the switches.
3. Save the `.pkt` only after it has been built.
4. Record the Packet Tracer version, actual outputs, deviations and simulator limitations.
5. Add no screenshots or result claims unless they come from an executed lab.

## Troubleshooting order

Check transit link state and masks, OSPF area/router IDs, passive interfaces, branch route advertisement, R2 default route, NAT interface labels, NAT ACL match and WAN service state. For SSH, check DNS domain, generated keys, local username and VTY transport settings.
