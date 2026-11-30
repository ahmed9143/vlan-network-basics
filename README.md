# VLAN and Network Basics: Reference Notes

Short reference notes on VLANs, subnetting and basic switch configuration. Written by Ahmed Elsayed as a personal study and reference project (CCNA-level topics).

## Example VLAN plan

| VLAN | Name | Subnet |
|---|---|---|
| 10 | Staff | 192.168.10.0/24 |
| 20 | Servers | 192.168.20.0/24 |
| 30 | Guest | 192.168.30.0/24 |
| 50 | CCTV | 192.168.50.0/24 |

## Cisco-style switch configuration

```
vlan 10
 name Staff
vlan 50
 name CCTV
interface gigabitEthernet0/1
 switchport mode access
 switchport access vlan 10
interface gigabitEthernet0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,50
```

Inter-VLAN routing is done on the firewall or a Layer 3 switch (one gateway address per VLAN).

## Subnetting quick table

| Prefix | Mask | Usable hosts |
|---|---|---|
| /24 | 255.255.255.0 | 254 |
| /25 | 255.255.255.128 | 126 |
| /26 | 255.255.255.192 | 62 |
| /27 | 255.255.255.224 | 30 |
| /28 | 255.255.255.240 | 14 |

## Troubleshooting commands

```
ping, tracert, nslookup, ipconfig /all, arp -a, netstat -ano
show vlan brief, show interfaces trunk, show mac address-table
```

## Checklist when a PC has no network

1. Cable and link light
2. Correct VLAN on the port
3. IP address (169.254.x.x means DHCP failed)
4. Gateway and DNS reachable
5. Firewall rule or port security blocking it
