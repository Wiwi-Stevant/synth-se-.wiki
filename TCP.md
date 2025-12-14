# 2.3. Le protocole TCP
Le *Transmission Control Protocol (TCP)* est décrit dans le **RFC 793**, avec des
amendements ultérieurs. Contrairement à UDP, TCP est un protocole *Stateful* qui offre
les services suivants :
* **Orienté connexion** : Nécessite l'ouverture et la fermeture explicites d'une
connexion entre deux entités communicantes.
* **Mode flux d'octets** : Transmet les données comme un flux continu d'octets sans
délimitation, permettant une taille variable de paquets et une réception asynchrone.
* **Fiable** : Garantit la reconstitution exacte du flux d'octets, sans erreur, perte ou
mélange.
### L'en-tête TCP
L'en-tête TCP est plus complexe et plus grand que celui d'UDP pour prendre en charge
ses services.
#### Structure de l'en-tête TCP
```
0 1 2 3
0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Source Port | Destination Port |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Sequence Number |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Acknowledgment Number |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Data | |U|A|P|R|S|F| |
| Offset| Reserved |R|C|S|S|Y|I| Window |
| | |G|K|H|T|N|N| |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Checksum | Urgent Pointer |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Options | Padding |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| data |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
#### Champs de l'en-tête TCP
* **Champs communs avec UDP** :
  * **Numéros de port source et destination** (16 bits chacun).
  * **Checksum TCP** (16 bits).
* **Champs spécifiques à TCP** :
  * **Numéro de séquence** : Identifie le premier octet de données du segment dans
le flux total. Utilisé pour reconstituer le flux et détecter les pertes. Commence
généralement par une valeur aléatoire pour des raisons de sécurité.
  * **Numéro d'accusé de réception (ACK number)** : Indique le numéro du
*prochain octet* attendu par le récepteur, confirmant la réception des octets précédents.
  * **Flags** (drapeaux) :
    * **ACK** : Indique que le champ ACK number est valide.
    * **RST** : Interruption immédiate de la connexion.
    * **SYN** : Demande d'ouverture de connexion.
    * **FIN** : Indique la fin des transferts dans une direction.
  * **Window** : Indique la quantité maximale d'octets pouvant être en transit (taille
de la fenêtre de réception). Les deux interlocuteurs utilisent la plus petite valeur
négociée.
  * **Data Offset** : Indique le décalage du début du payload (taille de l'en-tête
TCP), exprimé en mots de 32 bits (4 octets). Sur 4 bits, sa valeur est entre **0 et 15**.
    * Si aucune option : `Data Offset = 5` (5 x 4 = **20 octets**).
    * Maximum : `Data Offset = 15` (15 x 4 = **60 octets**).
  * **Urgent Pointer** : Utilisé avec le flag URG pour un traitement urgent de
données (non détaillé).
* La fragmentation est gérée par TCP, rendant les limitations de taille de payload moins
critiques que pour UDP.
### Déroulement d'une session TCP
Une session TCP normale comprend 3 phases :
1. **Établissement de la connexion** (vert) : L'initiateur s'assure de la disponibilité du
destinataire et les options TCP sont négociées.
2. **Échange de données** (jaune) : Communication bidirectionnelle de données.
3. **Fermeture de la connexion** (rouge) : Chaque direction de transmission est
clôturée.
  * En cas de problème, un segment avec le flag **RST** activé peut être envoyé
pour une fin abrupte et unilatérale, sans garantie de transmission complète des données.
#### Ouverture de connexion TCP : "Three-Way Handshake"
1. **Hôte A** envoie un segment **SYN** avec le premier numéro de séquence
(ISN_A).
2. **Hôte B** répond avec un segment **SYN-ACK** :
  * Le flag **ACK** valide la demande de A (ACK = ISN_A + 1).
  * Le flag **SYN** demande l'ouverture de la connexion de B vers A (SYN = ISN_B).
3. **Hôte A** envoie un segment **ACK** pour valider l'ouverture du flux B-A (ACK =
ISN_B + 1).
* Les numéros de séquence initiaux sont aléatoires pour la sécurité.
* Un segment SYN *consomme un octet* de données (incrémente le numéro de
séquence suivant).
* Un segment ACK *ne consomme pas* de numéro de séquence.
#### Transmission de données TCP
* Après l'établissement, les données sont échangées bidirectionnellement.
* Chaque segment peut contenir des données et/ou des accusés de réception (ACK).
* **Numéros de séquence et d'accusé de réception** :
  * Le numéro de séquence identifie le premier octet de données du segment.
  * Le numéro d'ACK indique le numéro du *prochain octet attendu* par le récepteur
(ex: si ABC (3 octets) est reçu avec Séquence 124, l'ACK sera 124 + 3 = 127).
* **Piggybacking** : Mécanisme permettant de combiner des données et des accusés
de réception dans un même segment TCP.
#### Détection des pertes de segments
* L'émetteur utilise un **timer de retransmission**.
* Si le timer expire avant la réception d'un ACK pour un segment envoyé, l'émetteur
considère le segment comme perdu et le retransmet.
#### Mécanismes de retransmission
* **Go-Back-N** :
  * Le récepteur jette les segments hors séquence (i.e., ceux qui ne correspondent pas
au numéro de séquence attendu).
  * L'émetteur retransmet tous les segments non acquittés à l'expiration du timer.
* **Selective Repeat** :
  * Le récepteur stocke temporairement les segments reçus hors séquence dans un
buffer.
  * Il utilise l'option **Selective Acknowledgement (SACK)** pour informer l'émetteur
des blocs d'octets reçus hors séquence.
  * L'émetteur, si SACK est supporté, ne retransmet que les segments perdus.
* **Algorithme hybride TCP** : Utilise une base Go-Back-N avec une stratégie de
réception proche du Selective Repeat.
* **Fast Retransmit** : Si l'émetteur reçoit trois ACK dupliqués pour le même
segment, il retransmet immédiatement le segment concerné sans attendre l'expiration du
timer, car cela indique une perte.
#### Fermeture de connexion TCP
* **Fermeture Gracieuse** : La connexion est bidirectionnelle. Chaque direction envoie
un **FIN** lorsqu'elle a terminé sa transmission, puis attend un **ACK** de
confirmation. La communication est entièrement terminée après les deux échanges FIN/
ACK, garantissant que toutes les données ont été reçues.
* **Fermeture Abrupte** : En cas d'événement imprévu (ex: arrêt d'application), un
segment avec le flag **RST** est envoyé, interrompant immédiatement la connexion.
Des données en transit peuvent être perdues.
### Usages de TCP
La **fiabilité** de TCP, bien que coûteuse en temps de retransmission, le rend adapté
aux applications nécessitant des transferts de données précis, tolérantes aux délais
instables.
* **HTTP** (Web)
* **SMTP, POP, IMAP** (emails)
* **FTP** (transfert de fichiers)
* **SSH** (accès distant)
* Certaines applications multimédia non interactives (streaming avec bufferisation).
### Les options TCP
Avec le temps, TCP a évolué, et de nouveaux mécanismes additionnels sont ajoutés via
des options pour assurer la rétro-compatibilité. Les options sont intégrées dans une
partie additionnelle et optionnelle de l'en-tête.
* **Détection des options** : Le champ **Data Offset** indique si des options sont
présentes.
  * `Data Offset = 5` (20 octets) : Pas d'options.
  * `Data Offset > 5` : Options présentes.
* Chaque option est un multiple de 8 bits ; l'en-tête complet doit être un multiple de 32
bits et peut être complété par du *padding* (bits à zéro).
* **Formats d'option** :
  * **Format court** : Un octet indiquant le type de l'option.
  * **Format long** : Trois champs (type, taille, octets de l'option).
* **Négociation** : Les options sont négociées lors de l'ouverture de connexion
(segments SYN et SYN+ACK). Une option est adoptée si les deux interlocuteurs la
supportent.
#### Exemples d'options
##### Options obligatoires
Toutes les implémentations TCP doivent supporter :
1. **End of Option List (Kind=0)** : Option courte. Indique la fin des options, utilisée si
les options ne sont pas alignées sur 32 bits et sont suivies de padding.
2. **No Operation (NOP) (Kind=1)** : Option courte. Utilisée pour aligner les options
sur des mots de 4 octets ("padding interne").
3. **Maximum Segment Size (MSS) (Kind=2, Length=4)** : Option longue. Précise la
taille maximum de segment (2 octets de données) supportée par l'émetteur.
##### Quelques options facultatives
1. **Window Scale (RFC7323) (Kind=3, Length=3)** :
  * Augmente la taille possible du champ Window au-delà des 16 bits.
  * L'octet de données est l'exposant en base 2 du facteur multiplicatif à appliquer à la
valeur de la fenêtre (ex: Scale=2 -> facteur 2^2 = 4).
  * Exige un `Data Offset` supérieur à 5 et peut nécessiter du padding.
2. **Timestamps (RFC7323) (Kind=8, Length=10)** :
  * Ajoute des informations temporelles aux segments pour mesurer le *Round Trip
Time (RTT)*.
  * Contient deux valeurs (4 octets chacune) si activé :
    * **Timestamp Value (TSval)** : Timestamp actuel de l'émetteur.
    * **Timestamp Echo Reply (TSecr)** : Copie du TSval du dernier segment reçu.
  * Le RTT est calculé par le récepteur en soustrayant TSecr de son horloge interne à
la réception.
3. **Selective Acknowledgements (SACK) (Kind=5)** :
  * Permet à TCP d'optimiser les retransmissions en supportant le "Selective Repeat".
  * Ajoute une liste de numéros de segments reçus de manière désordonnée (en plus
de l'ACK cumulatif).
  * La longueur dépend du nombre d'intervalles SACK (chaque intervalle est défini par
4 octets pour le début et 4 octets pour la fin de la plage de numéros de séquence).
  * Doit être négociée via l'option **SACK-PERMITTED** lors de l'ouverture de
connexion.
#### Exemple de trace avec un segment avec plusieurs options
Un segment **SYN-ACK** capturé avec Wireshark (filtre `tcp.options.timestamp &&
tcp.options.wscale && tcp.options.mss`) illustre plusieurs options :
* `Source Port = 993`, `Destination Port = 64937`
* `Data Offset = 10` (indique un en-tête de 40 octets, soit 20 octets d'options en plus
des 20 octets de base).
* `Window = 65535`
* **MSS** : Kind=2, Len=4, value = **1360 bytes**.
* **SACK Permitted** : Kind=4, Len=2. Permet l'utilisation future de SACK.
* **Timestamps** : Kind=8, Len=10, incluant TSval et TSecr.
* **NOP** : (1 octet) comme padding.
* **Window Scale** : Kind=3, Len=3, value = **8** (facteur multiplicatif de 2^8 =
256).
Total des options : 4 (MSS) + 2 (SACK Permitted) + 10 (Timestamps) + 1 (NOP) + 3
(Window Scale) = **20 octets**.