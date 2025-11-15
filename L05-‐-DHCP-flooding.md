_Inondation de requêtes DHCP (DHCP Flooding):_

_La taille des adresses IP disponibles dans un serveur DHCP est limitée.
• Le pirate inonde le serveur DHCP légitime jusqu’à ce que sa zone de
réservation soit saturée.
• Il peut alors active alors un serveur DHCP non autorisé sur le segment.
• Ce serveur DHCP non légitime répond aux requêtes des clients et fournis une adresse de
passerelle erronée afin d'intercepter le trafic._

source : le cours 


### Avant l'attaque : 

ne configurer que RT-01, SW-01, RED-01 et IT-01 pour l'instant

configurer RT-01 pour lui mettre une pool d'adresse : 

```
en
conf t
ip dhcp pool POOL_LAN
 network 10.1.0.0 255.255.255.0
 dns-server 1.1.1.1
 default-router 10.1.0.254
 exit

ip dhcp excluded-address 10.1.0.1 10.1.0.50
ip dhcp excluded-address 10.1.0.100 10.1.0.254

end
write memory
```

**Ne pas oublier** d'aller sur RT-01 pour mettre l'option dhcp (ne pas mettre sur RED-01 qui doit avoir l'ip .100) : 
<img width="413" height="195" alt="Capture d’écran du 2025-11-14 15-23-08" src="https://github.com/user-attachments/assets/87a374eb-f9a8-4067-ab65-f06fbaf8c1a4" />


***


Si on va sur le RT-01 et qu'on entre ```show ip dhcp binding``` on aura la liste des machines qui ont pris une adresse du routeur RT-01 et a l'inverse si on fait la même chose avec le routeur Rogue on aura rien de la commande.

Maintenant que on voit que tout ca bien, on peut configurer le routeur Rogue

```
conf t
hostname ROGUE-01
ip domain-name formation.lab

int f0/0
 ip add 10.1.0.253 255.255.255.0
 no shut
 exit

ip route 0.0.0.0 0.0.0.0 10.1.0.254

ip dhcp pool POOL_ROGUE
 network 10.1.0.0 255.255.255.0
 dns-server 1.1.1.1
 default-router 10.1.0.100
 exit

ip dhcp excluded-address 10.1.0.1 10.1.0.100
ip dhcp excluded-address 10.1.0.151 10.1.0.255

end
write memory
```

Cela permet d'avoir aussi une plage d'adresse ip mais différente de celle utilisé par le routeur RT-01

### L'attaque : 

Tout d'abord, éteindre IT-01 ainsi que le routeur rogue et ne garder d'allumé que RED-01, SW-01 et RT-01

on va sur RED-1, dans le terminal on tape `yersinia -I`. (ne pas oublier de mettre le terminal en grand écran sinon ca bloque) Sélectionner **F2** (mode DHCP) et **X** pour lancer l'attaque. pour arrêter l'attaque il faut appuyer sur **Q**
Pour plus de pédagogie, lancer une capture wireshark entre RED-01 et le switch.

après avoir arrêté l'attaque, aller sur RT-01 et taper `show ip dhcp binding` pour voir si les adresses sont bien prise. D'ailleurs si on laisse trop longtemps l'attaque se dérouler ca fait juste freeze le routeur (Attaque DOS)
Comme le montre cette capture d'écran, l'attaque peut très vite surcharger le routeur.
<img width="700" height="433" alt="Capture d’écran du 2025-10-17 09-38-50" src="https://github.com/user-attachments/assets/bfff6517-3040-481e-9113-161ac5bc3ec5" />

***


Maintenant on peut démarrer le routeur rogue attendre un peu et démarrer la machine IT-01. Aller dans le terminal de IT-01 et taper `ip addr show eth0`. normalement IT-01 aura une adresse du routeur rogue (10.1.0.102 par exemple)

Voilà la machine IT-01 a pris une adresse du routeur rogue avec comme passerelle par défaut l'ip de RED-01. Ce qui fait que RED-01 peut lire tout les paquets de IT-01 (attaque man in the middle). RED-01 n'a plus qu'a utiliser tcpdump => `tcpdump -i eth0 -n host <ip de la cible> -v` pour voir tout ce que fait IT-01

Mais si on s'arrête la et qu'on essaie de générer du traffic vers internet depuis IT-01 on n'y arrive pas pourquoi ?
Car pour l'instant le RED-01 reçoit les paquets de IT-01 mais il ne les retransmets pas, pour faire ca il faut activer l'ip forwarding : 

=> pour activer l'ip forwarding : 
`sysctl -w net.ipv4.ip_forward=1`


**question du cours** : 

Quel type de requête DHCP est utilisée ? Pourquoi ? => DHCPDiscover car c'est la requête qu'on envoie au serveur dhcp pour demander une adresse ip.

Qu'est-ce qui différencie un paquet légitime d'un autre ? rien, seul le comportement de la machine qui l'envoie peut indiquer si c'est légitime ou non.

Que se passe-t-il lorsque plusieurs serveurs DHCP sont présents dans un même sous-
réseau ? Normalement rien de spécial, les serveurs seront tous dépouillé de leurs adresse. 

Comment se protéger ? DHCP snooping

=> **comment fonctionne le dhcp snooping**: 
Le dhcp snooping s'active sur les switch et permettent de mettre des ports en "trusted" (pour les équipement légitime) et des ports en "untrusted" (pour les utilisateurs finaux). Cela permet au switch de bloquer des paquets qui semble être frauduleux (paquets dhcp qui viens d'un port untrusted)


Quelle est l'utilité des différentes options de Yersinia (concernant l'attaque DHCP) ? 
=> 

_Sending Raw packet_ : Ne sert qu'à tester la réponse du réseau par rapport à des paquest dhcp, ca n'envoie qu'un paquet.
_Sending Discover packet_ : CE qu'on fait pour surcharger le serveur DHCP.
_Creating DHCP rogue server_ : Créer un faux serveur DHCP pour voir comment réagit les clients dhcp du réseau
_Sending release packet_ : Envoyer des faux paquets de "release" pour essayer de dupé les clients et les faire abandonner leurs adresses ip.



