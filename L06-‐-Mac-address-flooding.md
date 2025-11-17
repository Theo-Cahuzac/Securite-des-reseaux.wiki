### Brève explication : 

La taille des tables d'adresses MAC d'un commutateur sont limitée, cela veut dire que si un pirate inondait d'adresses MAC le commutateur, celui-ci passerait en mode fail-open et diffuserait des paquets a tous les ordinateurs du réseau (comme un hub) donc le pirate pourrait voir tout les paquets qui passe par la (sur le même vlan).


### Avant l'attaque : 
- générer du traffic depuis IT-01 et RED-01.
- Afficher la table d'adresses mac du switch : `sh mac address-table dynamic` (ou `sh mac address-table count` pour juste avoir le nbr d'adresse mac)


### L'attaque : 

- Utiliser macof pour générer plein d'adresse mac et surcharger le switch
=> mais le switch à vraiment beaucoup d'espace : 

<img width="463" height="214" alt="Capture d’écran du 2025-11-17 15-13-48" src="https://github.com/user-attachments/assets/ae390680-b5ae-4437-a599-4eda804b7574" />

***



Après avoir laissé tourné macof pendant 1 minute : 

<img width="448" height="210" alt="Capture d’écran du 2025-11-17 15-16-19" src="https://github.com/user-attachments/assets/b0e1c2a9-a4ca-424a-87c1-34ea54b1d090" />

***


Messages du switch disant que le switch est en PLS (CPU hogging = un processus qui monopolise le processeur de manière excessive)

<img width="1425" height="140" alt="Capture d’écran du 2025-11-17 15-15-01" src="https://github.com/user-attachments/assets/f6057c21-dfc3-4936-b2ed-d66b8bea4027" />

Ca prend trop de temps, est-ce même capable de flood la table d'adresses MAC ?


***

**Qu'est-ce qui différencie une trame légitime d'une fausse ? **

=> principalement le faite que les adresses mac falcifié sont incohérente (Ne correspondent à aucun fabricants ou aucune plage attribué) De plus la forte abondance de trames de ce type provenant d'un seul et même port est assez flagrant. Normalement 1 adresse mac couplé avec un port mais la c'est des dizaines de milliers d'adresses mac lié à un port.

**Comment s'en protéger ?**
=> DHCP Snooping
=> Port sécurity : 

```
interface FastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky

```
=> si plus de 2 adresses mac viennent d'un même port -> violation donc la on met le port en mode "restrict" (le commutateur jette toutes les trames venant de l'adresse mac qui à enfreint la règle)

`switchport port-security mac-address sticky` sert à apprendre automatiquement et mémoriser les adresses MAC légitimes qui apparaissent sur un port, sans avoir à les configurer manuellement. Ces adresses deviennent des MAC sécurisées (secure MAC addresses).
