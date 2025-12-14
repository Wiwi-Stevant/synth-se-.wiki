## 3.2. Le DNS (Domain Name System)
* **Références :** CNP3, chap. Naming and adressing; CNP3, chap. The domain name
system.
* **Rôle du service :**
  * Permettre l'identification des machines par des *noms DNS* plutôt que des
adresses IP (difficiles à retenir).
  * Traduction de noms DNS en adresses IP (IPv4 et IPv6).
  * Localisation de services dans un réseau (ex: serveur mail).
  * Fonctionnalité **DNS inverse** : obtenir le nom de machine à partir d'une adresse
IP.
* **Historique :**
  * À l'origine : fichier `hosts` sur chaque machine, centralisé et difficile à maintenir
avec l'augmentation du nombre de machines.
  * Problèmes : complexité de mise à jour, difficulté de garantir l'unicité des noms
"plats".
  * **Apports du DNS :**
    * Système de nommage *hiérarchique* (ex: `tartempion.ephec.be`).
    * Architecture *décentralisée* (informations réparties sur multiples serveurs).
    * Protocole client-serveur pour les requêtes d'informations.
* **Nommage DNS :**
  * Composé d'un nom d'hôte et d'un ou plusieurs noms de domaines imbriqués.
  * **Domaines :** Divisions hiérarchiques gérées par des entités administratives.
  * **TLD (Top Level Domains) :** Sommet de la hiérarchie.
    * Géographiques (.be, .fr, .eu).
    * Génériques (.com, .gov, .edu).
    * Commerciaux (.airbus, .apple, .kinder).
    * Gérés par l'*IANA (Internet Assigned Numbers Authority)*.
  * **Sous-domaine :** Domaine inclus dans un domaine de plus haut niveau.
  * **FQDN (Fully Qualified Domain Name) :** Nom DNS complet, doit se terminer
par un point (ex: `www.ti.lln.ephec.be.`).
    * Le point final représente la *racine* de la hiérarchie DNS.
    * La lecture se fait de droite à gauche (racine -> TLD -> sous-domaines -> hôte).
    * L'oubli du point peut entraîner une complétion incorrecte par les serveurs.
* **Resource Records DNS (RR) :**
  * Format pour associer des noms DNS à des informations (ex: IP).
  * Contient les champs :
    * **Nom** de la ressource.
    * **Type** du RR.
    * **Classe :** Pratiquement toujours *IN* (Internet).
    * **TTL (Time To Live) :** Durée de validité.
    * **Données** (ex: adresse IP).
  * Types de RR courants :
    * **A :** Adresse IPv4 pour l'hôte spécifié.
    * **AAAA :** Adresse IPv6 pour l'hôte spécifié.
    * **NS :** Nom du serveur DNS du domaine.
    * **MX :** Serveur mail du domaine (avec priorité numérique).
    * **PTR :** Nom DNS pour une IP donnée (DNS inverse).
    * **CNAME :** Alias pour un autre nom DNS.
  * Les RRs d'un domaine sont regroupés dans le *fichier de zone*.
* **Architecture DNS :**
  * **Serveurs de noms (Name Servers / Serveurs autoritaires / SOA) :**
    * Stockent des sous-ensembles des informations DNS, décentralisant le système.
    * Le fichier `hosts` local ne contient plus que les informations propres à l'hôte
(ex: localhost).
    * Organisés hiérarchiquement, chaque domaine/sous-domaine a son serveur DNS.
    * Les clients doivent pouvoir découvrir le serveur DNS pertinent.
  * **Serveurs racines (Root Servers) :**
    * Au nombre de quelques dizaines.
    * Les clients DNS connaissent leurs adresses pour initier les requêtes et naviguer
dans la hiérarchie.
  * **Domaines, zones et délégation :**
    * Un serveur DNS peut déléguer la gestion d'un sous-domaine à un autre serveur
DNS.
    * **Zone :** Ensemble des machines *directement* contenues dans un domaine,
*à l'exclusion* des machines dans ses sous-domaines délégués.
    * Un serveur DNS pour un domaine contient :
      * Correspondances nom-IP pour les machines de *sa zone*.
      * Noms et adresses IP des serveurs DNS de ses *sous-domaines délégués*.
  * **Fichier de zone :**
    * Contient les Resource Records d'une zone.
    * Exemple de structure pour `example.com` :
```
; Fichier de zone externe pour le domaine example.com
$ORIGIN example.com.
$TTL 1h

@     IN     SOA     ns1.example.com. hostmaster.example.com. (
                2023111101 ;     Serial number
                1h ;     Refresh interval
                15m ;    Retry interval
                1w ;     Expire time
                1h ) ;   Default TTL

      IN     NS      ns1.example.com.
      IN     NS      ns2.provider-dns.com.

ns    IN     A       203.0.113.1
@     IN     A       203.0.113.2
www   IN     A       203.0.113.2
mail  IN     A       203.0.113.3
www   IN     AAAA    2001:db8::1

      IN     MX      10       mail.example.com.

ftp   IN     CNAME   www.example.com.

ss-domaine   IN      NS       ns1.ss-domaine.example.com.
ns1.ss-domaine       IN       A       203.0.114.1
```
* **Requête DNS complète (ex: `www.google.com`) :**
1. Client contacte un *serveur racine*.
2. Serveur racine redirige vers le serveur DNS du *TLD `.com`*.
3. Serveur DNS `.com` redirige vers le serveur DNS de *`google.com`*.
4. Serveur DNS `google.com` répond avec l'IP de `www.google.com`.
* **Délégation avec et sans Glue Record :**
  * **Sans Glue Record :** Le serveur DNS du sous-domaine délégué n'appartient
pas à cette zone (ex: `ns.ovh.net` pour `tartempion.be`). Le client doit faire une
requête DNS distincte pour trouver l'IP de ce NS.
  * **Avec Glue Record :** Le serveur DNS du sous-domaine appartient à cette
zone (ex: `ns.ephec.be` pour `ephec.be`). Pour éviter une dépendance circulaire
(besoin de l'IP du NS avant de pouvoir le contacter), le serveur DNS de plus haut niveau
(`.be` dans cet ex.) fournit l'IP du NS du sous-domaine (`ns.ephec.be`) comme
"information additionnelle" (le Glue Record).
* **Format des échanges DNS :**
  * Basé sur des échanges *requête/réponse* courts, contenant des *Resource
Records*.
  * Client envoie un RR sans données, serveur répond avec le RR de la requête et un
second RR avec les informations demandées.
  * En cas de redirection (délégation), le serveur répond avec des RRs "authoritative"
indiquant le nom du serveur du sous-domaine.
  * Les *Glue Records* sont inclus dans une section "records additionnels" si les
serveurs du sous-domaine appartiennent à ce même sous-domaine.
* **Paramètres pour la couche transport :**
  * Utilise *TCP* et *UDP* sur le **port 53**.
  * **UDP :** Pour la plupart des requêtes/réponses courtes (moins de 512 octets),
essentiel pour la rapidité.
  * **TCP :** Requis lorsque les informations échangées dépassent 512 octets (ex:
transferts de zone).
* **Optimisation du DNS :**
  * **Résolveur DNS :**
    * Serveur dédié qui effectue les *requêtes itératives* à la place des clients.
    * Simplifie la tâche des clients qui n'ont qu'à connaître l'IP du résolveur.
    * La requête client vers le résolveur est dite *récursive* (le résolveur s'occupe de
la recherche complète).
    * Les requêtes du résolveur vers les serveurs DNS publics sont *itératives* (ils
répondent avec des informations connues ou des redirections).
    * Différences entre Résolveur et Serveur de noms :

| Caractéristique | Serveur de noms public | Résolveur |
| :-------------------------- | :--------------------- | :------------------------- |
| Origine requêtes acceptées | Tout Internet | Uniquement postes du réseau|
| Requêtes traitées | Uniquement pour sa zone| N'importe lesquelles |
| Accepte requêtes récursives | Non | Oui |

* **Cache DNS :**
  * Mécanisme pour réduire le trafic et la charge sur les serveurs DNS en stockant
les informations obtenues.
  * **Niveaux de cache :**
    * Au niveau des *OS des postes utilisateurs*.
    * Au niveau des *serveurs DNS cache dédiés* (souvent les résolveurs).
  * Les informations sont conservées en cache pour la durée spécifiée par leur
*TTL*. Au-delà, elles sont considérées périmées et une nouvelle requête est lancée.
* **Le DNS pour les services internes :**
  * Les réseaux d'entreprise ont des services internes (intranet) non accessibles
publiquement.
  * Nécessitent un système DNS séparé de la hiérarchie publique.
  * Création d'un *domaine interne* et d'un *serveur de noms interne* dédié à cette
zone.
  * **Configuration du résolveur :**
    * Si la requête concerne un nom du domaine interne, la transmet au *serveur de
noms internes*.
    * Si la requête concerne l'Internet, effectue des requêtes itératives dans le DNS
public.
  * **Serveur de noms interne :**
    * Répond aux requêtes sur la base de son fichier de zone.
    * Contient des adresses IP privées.
    * Ne répond qu'aux requêtes provenant du réseau interne pour des raisons de
sécurité.
    * Exemple de fichier de zone interne :
```
; Fichier de zone interne pour le domaine internal.example.com
$ORIGIN internal.example.com.
$TTL 1h

@     IN     SOA     ns1.internal.example.com. hostmaster.example.com. (
                2023111101 ; Serial number
                1h     ; Refresh interval
                15m    ; Retry interval
                1w     ; Expire time
                1h )   ; Default TTL

      IN     NS      ns1.internal.example.com.

ns1   IN     A       192.168.0.1
@     IN     A       192.168.0.2
www   IN     A       192.168.0.3
```
* Comparaison des serveurs DNS en environnement d'entreprise :

| Caractéristique | Serveur de noms public | Serveur de noms interne | Résolveur |
| :-------------------------- | :-------------------------- | :---------------------------- | :---------------------------------- |
| Origine requêtes acceptées | Tout Internet | Uniquement postes du réseau interne | Uniquement postes du réseau interne |
| Requêtes traitées | Uniquement pour la zone publique (IP publiques) | Uniquement pour la zone interne (IP privées) | - Zone interne : Redirige vers NS interne. <br> - Internet : Requêtes itératives. |
| Accepte requêtes récursives | Non | Non | Oui |

* **DNS inverse (Reverse DNS) :**
  * Permet de récupérer le nom de machine à partir d'une adresse IP.
  * Utile pour l'administration (logs), la sécurité (authentification de serveurs mail) et
certaines applications.
  * Fonctionne via *Resource Records de type PTR*.
  * **Noms DNS inverses et RR PTR :**
    * Transforme l'IP en nom DNS hiérarchique en inversant l'ordre des octets et en
l'insérant dans le domaine `in-addr.arpa`.
    * Ex: IP `192.168.0.1` devient `1.0.168.192.in-addr.arpa`.
    * Syntaxe du RR PTR :
```
1.0.168.192.in-addr.arpa     IN     PTR     router.internal.example.com.
```
    * Commande `dig -x 192.168.0.1` ou `dig -t PTR 1.0.168.192.in-addr.arpa` pour
les requêtes DNS inverses.
  * **Zone DNS inverse :**
    * Organisée par *sous-réseau*.
    * Exemple de fichier de zone pour le subnet `192.168.0.0/24` :
```
$TTL 86400
$ORIGIN 0.168.192.in-addr.arpa. ; Nom de la zone

@     IN     SOA     ns1.internal.example.com. admin.internal.example.com. (
                2023110601 ; Serial
                3600 ; Refresh
                1800 ; Retry
                1209600 ; Expire
                86400 ) ; Minimum TTL

      IN     NS      ns1.internal.example.com.
1     IN     PTR     router.internal.example.com.
2     IN     PTR     www.internal.example.com.
3     IN     PTR     files.internal.example.com.
4     IN     PTR     workstation.internal.example.com.
```

    * La variable `$ORIGIN` définit le nom de la zone.  
    * Les noms DNS relatifs dans la zone inverse ne contiennent que le dernier octet de l'IP.
    * Le nom mappé à l'IP dans le RR PTR doit être un *FQDN complet*.
    * Dans un réseau d'entreprise, le serveur NS interne doit gérer deux zones : la *zone directe* et la *zone inverse*. Le résolveur doit également connaître ces deux zones.