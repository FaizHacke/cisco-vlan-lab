# Routing between two VLANs

Build a small office in Packet Tracer using a 2960 switch, a 1941 router and two PCs. Both PCs use a /24 mask. Connect the switch Gi0/1 to router Gi0/0.

| PC | Switch port | VLAN | IPv4 | Gateway |
|---|---|---|---|---|
| A | Fa0/1 | 10 | 192.168.10.10 | 192.168.10.1 |
| B | Fa0/2 | 20 | 192.168.20.10 | 192.168.20.1 |

## Configure the switch

```text
enable
configure terminal
vlan 10
 name STAFF
 exit
vlan 20
 name LAB
 exit
interface fa0/1
 switchport mode access
 switchport access vlan 10
 exit
interface fa0/2
 switchport mode access
 switchport access vlan 20
 exit
interface gi0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
end
```

Try pinging PC B from PC A. The switch separates the broadcast domains and the gateway is still offline.

## Configure the router

```text
enable
configure terminal
interface gi0/0
 no shutdown
 exit
interface gi0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 exit
interface gi0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
end
```

## Verify and diagnose

1. Run `show vlan brief` and `show interfaces trunk` on the switch. Expect Fa0/1 in VLAN 10, Fa0/2 in VLAN 20 and both VLANs forwarding on Gi0/1.
2. Ping each PC's gateway from that PC. Then retry `ping 192.168.20.10` from A after ARP completes. Expect replies.
3. In the simulated switch's Gi0/1 configuration, enter `switchport trunk allowed vlan 10`. PC B should lose gateway access while A retains it.
4. Restore `switchport trunk allowed vlan 10,20` and repeat both tests. Record the trunk output before and after the repair.
