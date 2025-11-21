correction tp firewall : 

sur cisco CML, d'abord faire toutes les connections avant de démarrer la machine sinon ca bloque. Si ca bloque, stoper le périphérique et le wiper.

GUEST est un alias réservé en interne

WAN toujours première interface
IT_IF em1 => 10.1.0.254
GUEST_IF em2 => 10.1.100.254


passer de la 2.7 à 2.8 => changer de branches
Règles bogon pour le WAN

Créer un Alias pour le IT_IF subnet et GUEST_IF subnet

Firewall/rules/GUEST_IF
on peut mettre des séparateurs

2 types de blocages

peut mettre des logs, utilse pour le traffic bloqué

Pourquoi bloquer DNS interne, car dans la doc pfsense peut créer des règles qui autorise même quand on à bloqué.

utile de mettre des alias, pour juste changer les alias plutôt que les règles

Tout ce qui n'est pas autorisé plus haut est bloqué et loggé
Status/System logs/firewall => pour avoir les logs

La croix c'est pour forcer l'arrêt de la règles : tue tout les états connu du firewall concernant cette règle. Interromp le trafic en cours qui l'utilisait

Service/DNS resolver
configurer les interfaces uniquements sur localhost, GUEST_IF et IT_IF rien d'autres.

Attend le même niveau pour l'examen !!
