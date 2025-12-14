Le *DHCP* (Dynamic Host Configuration Protocol) est un protocole de la couche
applicative, successeur de *BOOTP*, qui permet l'attribution dynamique d'adresses *IP*
et la distribution d'autres paramètres de configuration réseau aux postes clients. Il utilise
*UDP* (ports 67 et 68) et repose sur un échange de quatre messages principaux
(*DISCOVER*, *OFFER*, *REQUEST*, *ACK*), principalement via broadcast, pour
permettre à un client sans adresse *IP* de communiquer avec un serveur *DHCP*. Le
protocole supporte diverses architectures, y compris l'utilisation de relais *DHCP* et de
multiples serveurs pour des réseaux complexes.


## 3.1. Le service DHCP
### Rôle du service
* **Référence:** *RFC2131*
* **Problématique traitée:** L'adressage *IP* lors de la mise en place d'un réseau d'entreprise.
* **Configuration *IP* statique:**
  * Préférée pour les serveurs.
  * Raisons: stabilité, adresse constante, indépendance d'autres services.
* **Configuration *IP* dynamique:**
  * Préférée pour les utilisateurs.
  * Évite la configuration manuelle pour chaque nouvelle machine.
  * La machine utilisateur demande une adresse *IP* à un serveur dédié.
* **Protocole utilisé:** *DHCP* (Dynamic Host Configuration Protocol).
  * Successeur de *BOOTP*.
  * Hérite des numéros de ports *UDP 67* et *68*.
* **Informations distribuées par *DHCP*:**
  * Adresse *IP*.
  * Adresse du masque de sous-réseau (*subnet mask*).
  * Adresse *IP* de la passerelle (*gateway*) pour sortir du sous-réseau.
  * Adresse du résolveur *DNS*.
  * Etc.
### Paramètres pour la couche transport
* **Protocole de transport utilisé:** *UDP*.
* **Raisons de l'utilisation d'*UDP*:**
  * Supporte les envois en broadcast (non possible avec *TCP*).
  * Nécessite des échanges rapides de messages courts (l'établissement de connexion *TCP* prend du temps).
  * Intervient sur un réseau privé avec peu de pertes attendues.
* **Numéros de ports *UDP*:**
  * **Port 67:** Réservé au serveur *DHCP*.
  * **Port 68:** Réservé au client *DHCP*.
  * Le client doit être joignable sur un port bien connu en raison des transmissions *IP* broadcast.
### Format des messages DHCP
* Utilise le format de message du protocole *BOOTP*.
* **Champ clé:** "DHCP Message Type" (dans les options) pour indiquer le type de message (*Discover*, *Offer*, etc.).
* **Informations à observer dans les messages *BOOTP/DHCP*:**
  * **Flags Bootp - "Broadcast":** Indique si le client peut recevoir des messages unicast avant de recevoir formellement son adresse *IP*.
  * **"Your IP Address":** L'adresse *IP* proposée par le serveur au client.
  * **Option "53":** "DHCP Message Type" (*Discover*, *Offer*, *Request*, *Ack*, etc.).
  * **Options de durée de prêt d'adresse:** Ex: *IP Address Lease Time*.
  * **Option "55":** "Parameter Request List" - permet au client de demander desinformations supplémentaires.
  * **Autres options:** Masque de sous-réseau, *IP* du résolveur *DNS*, etc.
* **Exemple (Wireshark):** Message *DHCPREQUEST* (Option "53"), avec flag "broadcast" à zéro.
### Etapes d’un échange DHCP
* **Contexte:** Un poste nouvellement arrivé sur le réseau ne connaît rien de
l'adressage *IP* ni de la localisation du serveur *DHCP*. Il utilise le broadcast.
* **Les quatre messages principaux (*DORA*):**
1. **DHCPDISCOVER:**
  * **Émetteur:** Poste client.
  * **IP source:** `0.0.0.0` (car pas encore d'adresse).
  * **IP destination:** `255.255.255.255` (broadcast) pour contacter un ou
plusieurs serveurs *DHCP*.
  * **Contenu:** Éventuellement, liste des paramètres souhaités (masque,
gateway, *DNS*,…).
2. **DHCPOFFER:**
  * **Émetteur:** Un ou plusieurs serveurs *DHCP* (répondant à la requête
*DISCOVER*).
  * **Contenu:** Propose une adresse *IP*.
3. **DHCPREQUEST:**
  * **Émetteur:** Poste client (après avoir choisi une adresse *IP* parmi les
offres).
  * **Destination:** En broadcast (à tous les serveurs *DHCP*).
  * **But:**
    * Le serveur ayant proposé l'adresse peut confirmer la réservation.
    * Les autres serveurs savent que leur offre a été déclinée.
4. **DHCPACK:**
  * **Émetteur:** Serveur *DHCP* (confirmant l'allocation).
  * **Résultat:** Le client peut utiliser l'adresse *IP* allouée.
* **Importance du broadcast:**
  * Permet au client de communiquer avec tous les serveurs *DHCP*.
  * Permet aux serveurs de communiquer avec le client avant qu'il n'ait reçu son
adresse.
* **Tableau récapitulatif (Messages de broadcast par défaut):**
| Type de message | Émetteur | MAC source | IP source | IP destination |
| : --------------|: ------ :| : ------- :|: ------- :|-------------- :|
| DHCP Discover | Poste client | MAC client | 0.0.0.0 | 255.255.255.255|
| DHCP Offer | Serveur DHCP | MAC serveur | IP serveur| 255.255.255.255|
| DHCP Request | Poste client | MAC client | 0.0.0.0 | 255.255.255.255|
| DHCP Ack | Serveur DHCP | MAC serveur | IP serveur| 255.255.255.255|
* **Optimisation (réception unicast supportée par le client):**
* Certaines implémentations *TCP/IP* supportent la réception de messages *IP*
unicast avant la finalisation de l'échange *DHCP*.
* Permet de limiter les broadcasts *DHCP*.
* **Signalisation:** Le client met le flag *bootp/dhcp* "broadcast" à zéro.
* **Tableau récapitulatif (Messages unicast possibles si flag broadcast à 0):**

| Aligné à gauche  | Centré          | Aligné à droite |
| :--------------- |:---------------:| -----:|
| Aligné à gauche  |   ce texte        |  Aligné à droite |
| Aligné à gauche  | est             |   Aligné à droite |
| Aligné à gauche  | centré          |    Aligné à droite |


| Type de message | Émetteur | MAC source | IP source | IP destination |
|-----------------|--------------|-------------|-----------|----------------|
| DHCP Discover | Poste client | MAC client | 0.0.0.0 | 255.255.255.255|
| DHCP Offer | Serveur DHCP | MAC serveur | IP serveur| IP client |
| DHCP Request | Poste client | MAC client | 0.0.0.0 | 255.255.255.255|
| DHCP Ack | Serveur DHCP | MAC serveur | IP serveur| IP client |
### Architecture DHCP
* **Architecture de base (Schéma A - petit réseau):**
* Échanges client-serveur sur un même réseau *IP*.
* Un unique serveur *DHCP* peut gérer tous les postes utilisateurs.
* **Réseaux complexes avec plusieurs segments/subnets (Schéma B):**
* Un serveur *DHCP* doit gérer l'attribution d'*IPs* pour plusieurs sous-réseaux.
* **Relais DHCP (DHCP Relay):**
* Généralement des routeurs.
* Identifient les requêtes *DHCP DISCOVER* broadcastées.
* Relayent ces requêtes (et les messages subséquents) en unicast au serveur
*DHCP*.
* **Redondance ou équilibrage de charge (Schéma C):**
* Utilisation de plusieurs serveurs *DHCP*.
* Le protocole est conçu pour que le client puisse recevoir plusieurs propositions
(*DHCPOFFER*), en sélectionne une et décline les autres via *DHCPREQUEST* en
broadcast.