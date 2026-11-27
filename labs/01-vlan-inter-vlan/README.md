# Lab 01 — VLANs and Inter-VLAN Routing

**Target:** Cisco Packet Tracer 9.0.1  
**Status:** Instructions only; not built or executed.

## Objectives

Create VLANs and trunks, implement router-on-a-stick, relay DHCP, isolate Guest traffic and verify each layer. Use the port map in [docs/addressing-table.csv](../../docs/addressing-table.csv).

## Reference devices

- SW1 and SW2: Cisco 2960 switches.
- R1: Cisco 2911 router.
- Four PCs, one printer, one admin PC and one services server.
- Interface names below assume those models; confirm names in the simulator before applying configuration.

## 1. Build the physical topology

1. Place the devices and connect cables exactly as listed in the addressing table.
2. Connect R1 `G0/0` to SW1 `G1/0/1`.
3. Connect SW1 `G1/0/2` to SW2 `G1/0/1`.
4. Connect endpoints to their assigned access ports.
5. Leave unused ports shut down and label devices in the workspace.

Save an initial `.pkt` only after the topology exists. Capture a build note, not a claimed result.

## 2. Create VLANs and management SVIs

On SW1:

```text
enable
configure terminal
vlan 10
 name STAFF
vlan 20
 name GUEST
vlan 30
 name MANAGEMENT
vlan 999
 name UNUSED-NATIVE
interface vlan30
 ip address 192.168.30.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.30.1
end
```

On SW2, create the same VLANs, then configure:

```text
configure terminal
interface vlan30
 ip address 192.168.30.3 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.30.1
end
```

## 3. Configure access ports

SW1:

```text
configure terminal
interface range GigabitEthernet1/0/3 - 4
 switchport mode access
 switchport access vlan 10
exit
interface GigabitEthernet1/0/5
 switchport mode access
 switchport access vlan 20
exit
interface GigabitEthernet1/0/6
 switchport mode access
 switchport access vlan 10
exit
interface range GigabitEthernet1/0/7 - 8
 switchport mode access
 switchport access vlan 30
exit
end
```

SW2:

```text
configure terminal
interface GigabitEthernet1/0/2
 switchport mode access
 switchport access vlan 10
exit
interface GigabitEthernet1/0/3
 switchport mode access
 switchport access vlan 20
exit
end
```

## 4. Configure 802.1Q trunks

Apply this block to SW1 `G1/0/1`, SW1 `G1/0/2` and SW2 `G1/0/1`:

```text
configure terminal
interface GigabitEthernet1/0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 switchport trunk native vlan 999
 no shutdown
end
```

On SW1, change the interface line to `GigabitEthernet1/0/2` for the second trunk. Confirm both ends use the same allowed and native VLANs.

## 5. Configure R1 router-on-a-stick

```text
configure terminal
interface GigabitEthernet0/0
 no ip address
 no shutdown
exit
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
exit
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
exit
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
exit
end
```

R1 routes between VLANs; the switches do not perform inter-VLAN routing.

## 6. Configure DHCP services and relay

1. On `SERVICES`, set `192.168.30.10/24`, gateway `192.168.30.1` and DNS `192.168.30.10`.
2. In the DHCP service, create a `STAFF` pool for `192.168.10.0/24`, addresses `.100-.110`, gateway `192.168.10.1` and DNS `192.168.30.10`.
3. Create a `GUEST` pool for `192.168.20.0/24`, addresses `.100-.110`, gateway `192.168.20.1` and DNS `192.168.30.10`.
4. Set the service to `On`.
5. In the DNS service, add an A record for `www.lab.test` pointing to `192.168.30.10`; set the service to `On`.

On R1, relay client broadcasts from each VLAN to the server:

```text
configure terminal
interface GigabitEthernet0/0.10
 ip helper-address 192.168.30.10
exit
interface GigabitEthernet0/0.20
 ip helper-address 192.168.30.10
exit
interface GigabitEthernet0/0.30
 ip helper-address 192.168.30.10
exit
end
```

Set all four client PCs to DHCP. Set `Printer` to `192.168.10.10/24`, gateway `192.168.10.1`; set `Admin-PC` to `192.168.30.100/24`, gateway `192.168.30.1`.

## 7. Apply Guest isolation

The ACL allows Guest DNS, blocks Guest access to Staff and Management, and permits other traffic. Apply it inbound on the Guest subinterface so it filters routed Guest traffic.

```text
configure terminal
ip access-list extended GUEST-ISOLATION
 permit udp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 53
 permit tcp 192.168.20.0 0.0.0.255 host 192.168.30.10 eq 53
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 permit ip any any
exit
interface GigabitEthernet0/0.20
 ip access-group GUEST-ISOLATION in
exit
end
```

Do not apply this ACL to Staff or Management subinterfaces.

## 8. Verify behaviour

Perform tests only after the lab has been built; record actual output.

| Test | Expected observation |
| --- | --- |
| `show vlan brief` on both switches | VLANs 10, 20, 30 and 999 exist; expected access ports are assigned. |
| `show interfaces trunk` | R1 and inter-switch trunks carry 10, 20 and 30; native VLAN is 999. |
| PC `ipconfig /all` | DHCP address, mask, gateway and DNS match the relevant pool. |
| Staff PC ping printer `192.168.10.10` | Successful same-VLAN test. |
| Staff PC ping Admin-PC `192.168.30.100` | Successful permitted inter-VLAN test. |
| Admin-PC `nslookup www.lab.test` | Resolves to `192.168.30.10`. |
| Guest PC ping Staff PC | Blocked by policy; confirm with ACL counters. |
| Guest PC ping SW1 management `192.168.30.2` | Blocked by policy. |
| Guest PC `nslookup www.lab.test` | DNS succeeds despite isolation. |

Useful commands:

```text
show interfaces status
show interfaces trunk
show running-config
show ip interface brief
show ip route
show access-lists
show ip interface GigabitEthernet0/0.20
```

## 9. Save and document

1. Resolve or record every failed test.
2. Save the startup configuration on switches and R1.
3. Save the `.pkt` file with a versioned filename.
4. Complete [docs/verification-checklist.md](../../docs/verification-checklist.md) for applicable items.
5. Add only genuine, sanitized evidence created during execution.

## Troubleshooting order

Check physical link state, access VLAN, trunk allowed/native VLANs, subinterface state, gateway, DHCP pool/helper address and finally ACL match direction. Change one layer at a time and record deviations.
