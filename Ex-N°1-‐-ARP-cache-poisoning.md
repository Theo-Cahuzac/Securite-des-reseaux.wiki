Prérequis : 
- Avoir de la connectivité vers internet

Il faut d'abord capturer l'état initial du réseau (avant l'attaque)

### PC cible IT-01 : 

```
#Voir son addresse MAC
ip addr show eth0 # => output recherché : link/ether xx:xx:xx...

#Pour voir la table ARP
arp -n

#Tester la connectivité
ping 1.1.1.1
```

### PC attaquant RED-01 : 

```
#Voir son addresse mac
ip add show eth0 #eth0 est l'interface de sortie vers le switch

#Voir la table ARP
arp -n

```

### Routeur RT-01 : 

```
show ip arp
```

### Important : 

Noter quelle adresse mac correspond à quelle ip


## ATTAQUE : 

vérifier que RED-01 à le forwarding d'activé : 

```
cat /proc/sys/net/ipv4/ip_forward #output => 1 = activé; 0 = désactivé

#pour l'activer 
sysctl -w net.ipv4_ip_forward=1