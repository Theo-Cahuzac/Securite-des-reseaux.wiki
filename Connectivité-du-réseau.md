Topologie : 
- internet(nat)
- RT-01 (routeur cisco 3725) 10.1.0.254/24
- SW-01 (switch cisco) 10.1.0.241/24
- IT-01 (cible) 10.1.0.1/24
- RED-01 (attaquant) 10.1.0.100/24

### Routeur RT-01 : 

```en
conf t
hostname RT-01
ip domain-name formation.lab

line console 0
 logging synchronous
 exit

int f0/1
 description WAN
 ip add dhcp
 ip nat outside
 no shut
 exit

int f0/0
 description LAN
 ip add 10.1.0.254 255.255.255.0
 ip nat inside
 no shut
 exit

ip access-list standard ACL_NAT
 permit 10.1.0.0 0.0.0.255
 exit

ip nat inside source list ACL_NAT interface f0/1 overload

end
write memory
```

### Switch SW-01 : 

```en
conf t
hostname SW-01
ip domain-name formation.lab

line console 0
 logging synchronous
 exit


no ip routing -> si vous utilisez un switch L3 /!\

int vlan 1
 ip address 10.1.0.241 255.255.255.0
 no shut
 exit

ip default-geteway 10.1.0.254

end
write memory
```

### PC cible IT-01 : 
Clique gauche => configure => "Network configuration" edit =>

```
auto eth0
iface eth0 inet static
    address 10.1.0.1
    netmask 255.255.255.0
    gateway 10.1.0.254
    up echo nameserver 1.1.1.1 >> /etc/resolv.conf
```

PC attaquand RED-01 : 
Clique gauche => configure => "Network configuration" edit =>

```
auto eth0
iface eth0 inet static
    address 10.1.0.100
    netmask 255.255.255.0
    gateway 10.1.0.254
    up echo nameserver 1.1.1.1 >> /etc/resolv.conf
```

Pour voir sir tout fonctionne : aller sur IT-01 et RED-01 et générer du traffic vers internet (ping 1.1.1.1, aller sur firefox, etc.)
ip route si qlq ne va pas pour voir par ou passe la trame.