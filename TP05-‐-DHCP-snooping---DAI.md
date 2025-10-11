```
en 
conf t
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
```

Le principe du dhcp snooping (sécurité sur switch qui intervient au deuxième niveau du modèle OSI) est que le protocole contrpole l'ensemble des info dhcp passant par le commutateur (Discovery, offer, etc.) et que seul les paquets provenant du serveur "digne de confiance" sont transmis au client.
Donc un serveur non autorisé peut recevoir les paquet DHCPDISCOVER et peut envoyer le paquet DHCPOFFER mais ce paquet n'arrivera jamais au client.

```
ip dhcp snooping #=> active le protocole
no ip dhcp snooping information option #=> désactive l'option 82 
#l'option 82 ou informations d'agent relais DHCP (pour quand le serveur dhcp n'est pas sur le même site/réseau, ca permet au switch d'ajouter des info en en-tête pour que le serveur dhcp mettent la bonne ip (grossièrement)

ip dhcp snooping vlan 1 #active pour le vlan1
int g3/3
	ip dhcp snooping trust #on fait confiance a cette interface
	ip dhcp snooping limit rate 100 #limite le nbr de message dhcp que l'inteface peut recevoir par seconde
```
	
	
	
limitations : 
	ne bloque pas les attaque par saturation (dhcpdiscover)
	ne bloque pas le arp spoofing (mais on voit le DAI plus tard dans le tp)
	

Dynamic arp inspection
protocol pour surveiller les couples adresse MAC - adresse ip 
si l'environnement réseau n'est pas configuré en DHCP, DAI se réfère à une ACL (rappel, ACL = Access list) ARP

concrètement comment ca fonctionne : 
DAI vérifie si les paquets ARP correspondent aveec les entrées de la dhcp snooping binding table (table qui regroupe mes add ip, mac, port et vlan)

```
ip arp inspection vlan 1 (active le DAI sur le vlan 1)

int g3/3
	ip arp inspection trust #fait confiance a ce port pour le DAI
	exit
	
```
	
```
arp access-list VL1-MAC-ALLOWED
	permit ip host 10.1.0.52 mac 0242.5d99.bb00 0000.0000.0000
#les 0 sont le wild card mac

ip arp inspection filter VL1-MAC-ALLOWED vlan 1
	#Tous les paquets arp sur le vlan 1 seront vérifiés contre la liste et si il ne correspondent pas, ils seront bloqués.
	#donc seul ceux dans la liste peuvent envoyer des paquets arp
	#donc la pour l'instant, il n'y à que RED-01 qui est autorisé à envoyer des paquets ARP.
```