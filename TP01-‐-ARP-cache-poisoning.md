Prérequis : 
- Avoir de la connectivité vers internet

Il faut d'abord capturer l'état initial du réseau (avant l'attaque)

PC cible IT-01 : 

```
#Voir son addresse MAC
ip addr show eth0 # => output recherché : link/ether xx:xx:xx...

#Pour voir la table ARP
arp -n

#Tester la connectivité
ping 1.1.1.1
```

PC attaquant RED-01 : 

```
#Voir son addresse mac
ip add show eth0 #eth0 est l'interface de sortie vers le switch

#Voir la table ARP
arp -n

```

Routeur RT-01

```


