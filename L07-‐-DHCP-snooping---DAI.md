

### Comment fonctionne dhcp snooping : 
Le dhcp snooping est une sécurité qui est mise sur le switch, il intervient au deuxième niveau du modèle d'OSI.
Le protocole contrôle l'ensemble des infos dhcp passant par le commutateur (DHCPDISCOVER, DHCPOFFER, etc.) Seul les paquets provenant du serveur dhcp "digne de confiance" sont transmis au client.

Donc un serveur non autorisé peut recevoir les paquet DHCPDISCOVER et peut envoyer le paquet DHCPOFFER mais ce paquet n'arrivera jamais au client.

```
ip dhcp snooping
no ip dhcp snooping information option 
ip dhcp snooping vlan 1 #active le dhcp snooping pour le vlan1
int g3/3
	ip dhcp snooping trust
	ip dhcp snooping limit rate 100
end
write memory
```
### Explication de chaque commande : 
- ip dhcp snooping => active le protocole 
- no ip dhcp snooping information option => désactive l'option 82

L'option 82 ou "informations d'agent relais DHCP" (c'est pour quand le serveur dhcp n'est pas sur le même site/réseau, ca permet au switch d'ajouter des infos en en-tête pour que le serveur dhcp mettent la bonne ip (grossièrement))
- ip dhcp snooping vlan 1 => active le dhcp snooping pour le vlan 1
- ip dhcp snooping trust => dit au commutateur de faire confiance à cette interface
- ip dhcp snooping limit rate 100 => limite le nombre de messages dhcp que l'interface peut recevoir par seconde
	
	
### Limitations : 
- ne bloque pas les attaque par saturation (dhcpdiscover)
- ne bloque pas le arp spoofing (mais on voit le DAI plus tard dans le tp)
	
**Analyser les résultats avec les commandes ci-dessous**
```
sh ip dhcp snooping

sh ip dhcp snooping binding vlan 1

```

sh ip dhcp snooping binding vlan 1 : demandes au switch d’afficher uniquement les bindings associés au VLAN 1 (Voir quels clients DHCP sont légitimes dans le VLAN 1, qui à réussi à obtenir une add dhcp)


Même si on fait `clear dhcp binding *` les machines linux gardent quand même leurs ip car ca ne fait que vider la table du routeur mais en aucun cas ca révoque le bail


### Dynamic arp inspection : 
Protocole pour surveiller les couples adresse MAC - adresse ip, si l'environnement réseau n'est pas configuré en DHCP, DAI se réfère à une ACL (rappel, ACL = Access list) ARP

### Concrètement comment ca fonctionne : 
DAI vérifie si les paquets ARP correspondent aveec les entrées de la dhcp snooping binding table (table qui regroupe mes add ip, mac, port et vlan)

```
ip arp inspection vlan 1

int g3/3
	ip arp inspection trust
	exit
	
```

- ip arp inspection vlan 1 => active le DAI sur le vlan 1
- ip arp inspection trust => fait confiance a ce port pour le DAI
	

```
arp access-list VL1-MAC-ALLOWED
	permit ip host 10.1.0.52 mac 0242.5d99.bb00 0000.0000.0000
        ! Les 0 sont le wild card mac

ip arp inspection filter VL1-MAC-ALLOWED vlan 1
	! Tous les paquets arp sur le vlan 1 seront vérifiés contre la liste et si il ne correspondent pas, ils seront bloqués.
	! Donc seul ceux dans la liste peuvent envoyer des paquets arp
	! Donc la pour l'instant, il n'y à que RED-01 qui est autorisé à envoyer des paquets ARP.
```



Si on essaie de faire `arpspoof -i eth0 -t 10.1.0.51 10.1.0.254` => le switch bloque les paquets (mais pas le port, le port reste actif)
```
SW-01(config)#
*Nov 20 13:06:53.159: %SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Res) on Gi0/2, vlan 1.([c201.182f.0000/10.1.0.254/0000.0000.0000/10.1.0.1/13:06:53 UTC Thu Nov 20 2025])
*Nov 20 13:06:54.159: %SW_DAI-4-DHCP_SNOOPING_DENY: 1 Invalid ARPs (Res) on Gi0/2, vlan 1.([c201.182f.0000/10.1.0.254/0000.0000.0000/10.1.0.1/13:06:54 UTC Thu Nov 20 2025])

```