# 2.2. Le protocole UDP
* **Définition**: Le *User Datagram Protocol* (UDP) est un protocole de transport.
* **Référence**: Défini dans le *RFC768*.
* **Caractéristiques principales**:
  * **Sans connexion**: Pas d'établissement de session préalable.
  * **En mode datagramme**: Chaque paquet (datagramme) est traité
indépendamment.
  * **Non fiable**: Ne garantit pas la livraison, l'ordre ou l'absence de duplicatas,
mais inclut un mécanisme de *détection d'erreurs*.


## L'en-tête UDP
L'en-tête d'UDP est simple et reflète le service qu'il fournit.
```
0 7 8 15 16 23 24 31
+--------+--------+--------+--------+
| Source | Destination |
| Port | Port |
+--------+--------+--------+--------+
| | |
| Length | Checksum |
+--------+--------+--------+--------+
| |
| data octets ... |
+-----------------------------------+
```
* **Champs de l'en-tête**:
  * **Port source** (*16 bits*): Numéro de port de l'application émettrice.
  * **Port destination** (*16 bits*): Numéro de port de l'application réceptrice.
  * **Longueur** (*16 bits*): Indique la longueur totale du segment UDP (en-tête
UDP + *payload*).
    * Le champ IP "Total Length" étant limité à *16 bits*, un paquet IP ne peut
excéder *65535 octets* (64ko).
    * UDP ne supporte pas la fragmentation des données, le segment UDP (en-tête +
*payload*) ne doit pas dépasser cette limite moins la taille de l'en-tête IP.
  * Contenu transférable (*payload*) maximal :
    * **IPv4**: *65507 octets* (65535 - 8 octets d'en-tête UDP - 20 octets d'entête
IP).
    * **IPv6**: *65467 octets* (65535 - 8 octets d'en-tête UDP - 60 octets d'entête
IP).
  * **Checksum** (*16 bits*): Permet de vérifier l'intégrité des données (détection
de corruption pendant la transmission).
* **Taille de l'en-tête UDP**: *8 octets* (*64 bits*).
* **Vérification des tailles maximales**:
  * **En IPv4**: *65507 octets* (payload UDP max) + *8 octets* (en-tête UDP) +
*20 octets* (en-tête IP) = *65535 octets* (paquet IP complet).
  * **En IPv6**: *65467 octets* (payload UDP max) + *8 octets* (en-tête UDP) +
*60 octets* (en-tête IP) = *65535 octets* (paquet IP complet).
  * *Note*: L'option IPv6 "*Jumbogram*" permet d'étendre le champ "Total Length"
au-delà de 16 bits pour des paquets de très grande taille.
## Usages d'UDP
UDP est utilisé par des applications pour lesquelles :
* Le *délai de transmission* doit être minimisé.
* Les *pertes de données* n'ont pas d'impact important sur la communication (ex:
téléphonie).
* La couche applicative possède son propre mécanisme de récupération des pertes.
**Exemples de protocoles et applications utilisant UDP**:
* **Domain Name System (DNS)**: Lorsque les messages sont courts (peut aussi
utiliser TCP).
* **Network File System (NFS)**: Pour les requêtes/réponses courtes.
* **DHCP**: Sur les réseaux locaux fiables, pour les échanges requêtes/réponses
courts.
* **Applications de jeu**: Échanges fréquents de messages courts (localisation,
actions des joueurs), faible délai essentiel.
* **Voix/Vidéo sur IP en mode interactif** (téléphonie, visioconférence): Un délai trop
long affecte davantage la qualité perçue que des pertes occasionnelles.