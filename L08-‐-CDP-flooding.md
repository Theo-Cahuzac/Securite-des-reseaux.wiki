### Rappel de ce qu'est le CDP (Cisco Discovery Protocol) : 
- Protocole propriétaire de cisco qui permet aux équipements réseau de s'échanger des informations (nom de l'appareil, ip, version du système, etc.) Il sert essentiellement à faciliter le boulot de l'admin réseau.


### Problème : 
- Des personnes malveillantes peuvent en profiter pour faire du CDP flooding (grossièrement c'est du DoS), on envoie une très grand nombre de trame CDP qui va surcharger le switch et le faire ralentir/planter en plus de saturer sa table CDP.

source : https://medium.com/@suppaboy/cdp-flood-attack-on-cisco-switches-da1ccb0fd28f

### "Solution" : 
- Désactiver le CDP (sur toutes les interfaces!)

  **Faite d'abord l'attaque avant de le désactiver**

```
      int range g0/0-3
         no cdp enable
      exit
      no cdp run
```

D'abord envoyer un paquet CDP et après quelques temps le switch enverra une réponse avec des TLV (Type-Length-Value) : 
- Device ID
- Port ID
- IP Address
- software version
- etc.

Ca permet à un attaquand de cartographier le réseau qu'il veut d'attaquer.


### L'attaque : 

On va sur RED-01, dans le terminal on tape "yersinia -I" 

=> f1 pour cdp 

=> x lancer l'attaque 


### Pendant l'attaque sur le switch : 

<img width="1580" height="138" alt="Capture d’écran du 2025-10-17 09-29-00" src="https://github.com/user-attachments/assets/04000084-14b9-44fe-ab79-ba112272b445" />

**cpu hogging** = "_CPU hogging refers to a situation where a program or process uses an excessive amount of CPU resources, leading to performance degradation for other applications or processes running on the same system._"

=> source : https://www.quora.com/What-is-CPU-hogging (à ne pas confondre avec le "hogging" dont j'ai appris l'existance en cherchant l'autre définition et c'est répugnant)

(fun fact : mon pc a aussi freeze)


***


capture wireshark : 

<img width="950" height="450" alt="Capture d’écran du 2025-10-17 08-57-53" src="https://github.com/user-attachments/assets/d60c50c4-5c82-4146-9ecd-156ab71e1471" />

***


<img width="769" height="530" alt="Capture d’écran du 2025-10-17 09-17-22" src="https://github.com/user-attachments/assets/54812f58-3ca0-476b-92e4-ac96629bab74" />

***

<img width="700" height="433" alt="Capture d’écran du 2025-10-17 09-38-50" src="https://github.com/user-attachments/assets/92c9bb0f-c4cd-42b3-9d4e-8ae9d24669df" />

***

résultat commande "sh cdp neighbors" : 
```

```

### Limites : 
?


### Comment se protéger : 
- Désactiver CDP comme montré au début
- Ne laisser CDP que sur les ports de confiance (même si c'est conseillé de le désactiver sur tout l'appareil)

