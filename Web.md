# Notes sur la Couche Applicative : Le World Wide Web
Le World Wide Web (WWW) est un réseau de documents basé sur le modèle client/
serveur, défini par le format de document HTML, un système d'adressage standardisé
(URI), et le protocole HTTP pour l'échange de documents. Le protocole HTTP a évolué
vers des versions sécurisées (HTTPS) et plus performantes (HTTP/2, HTTP/3).
## 3.3. Le World Wide Web
- **Modèle**: Client/serveur.
- **Composants clés**:
  - **Format de document**: HTML (HyperText Markup Language).
  - **Système d'adressage**: URI (Uniform Resource Identifier).
  - **Protocole d'échange**: HTTP (HyperText Transfer Protocol).
- **Évolution d'HTTP**: De la version 0.9 aux versions sécurisées (HTTPS), 2 et 3,
avec une prédominance historique de HTTP/1.1.
### Les URI
Un *Uniform Resource Identifier (URI)* est une chaîne de caractères pour identifier et
localiser une ressource sur le web.
- **RFC**: Défini dans le *RFC 3986*.
- **Types d'URI**:
  - **URL (Uniform Resource Locator)**: Identifie et *localise* une ressource.
  - **URN (Uniform Resource Name)**: Identifie une ressource de manière unique et
persistante, sans indiquer sa localisation (ex: *ISBN* d'un livre).
- **Composition d'un URI**:
1. **Schéma (scheme)**: Obligatoire, donne un cadre d'interprétation (ex: `http`,
`ftp`, `mailto`, `tel`). Terminé par `:`.
2. **Champ d'autorité (non obligatoire)**: Identifie la partie responsable. Commence
par `//`, contient:
    - Identifiant utilisateur (facultatif, suivi de `@`).
    - Hôte (nom DNS, adresse IPv4/IPv6, IPv6 entre crochets).
    - Numéro de port (facultatif, précédé de `: `).
3. **Chemin d'accès (obligatoire)**: Similaire aux systèmes de fichiers UNIX, mais
ne reflète pas nécessairement une hiérarchie physique sur le serveur.
4. **Composant "query" (optionnel)**: Débutant par `?`, contient des informations
supplémentaires (souvent `clé=valeur`).
5. **Fragment**: Débutant par `#`, indique une information de niveau secondaire
dans la ressource (ex: `id` d'un élément HTML).
### Le language HTML
- **HTML (HyperText Markup Language)**: Langage de balisage pour définir le format
des documents web.
- **Fonctionnalité**: Intègre des annotations de formatage (*tags*) et permet les
*liens hypertextes* (`<a href="URI">Nom du lien</a>`).
- **Exemple de structure**:
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Titre du document</title>
  </head>
  <body>
    <h1>Titre de section 1</h1>
    <p>Paragraphe de texte, faisant référence à une <a href="https://
www.somewhere.out/page.html">ressource</a>.</p>
  </body>
</html>
```
### Le protocole HTTP
- **HTTP (HyperText Transport Protocol)**: Protocole client/serveur basé sur des
échanges textuels, utilisant *TCP* pour un transport fiable.
- **Ports par défaut**:
  - **HTTP**: *TCP 80*.
  - **HTTPS (sécurisé par TLS)**: *TCP 443*.
- **Standardisation**: *RFC 3112* pour HTTP/1.1.
#### Format des messages
Deux types de messages: requêtes (client vers serveur) et réponses (serveur vers
client).
##### Requêtes HTTP
Contiennent trois éléments:
1. **Première ligne**:
    - *Méthode*: Type de requête (GET, POST, PUT, DELETE, HEAD, etc.).
    - *URI*: Du document demandé.
    - *Version d'HTTP*: Utilisée par le client.
2. **En-tête**: Paramètres optionnels (obligatoire `Host` depuis HTTP/1.1). Terminé
par une ligne vide.
    - *Host*: Nom DNS du serveur.
    - *If-modified-since*: Demande la ressource si modifiée.
    - *Referrer*: URI du document source du lien.
    - Champs MIME: `Content-Length`, `Content-Type` (ex: `text/html`), `Content-
Encoding` (ex: `x-gzip`).
3. **Document MIME facultatif**: Corps de la requête.
##### Réponses HTTP
Contiennent trois parties:
1. **Ligne de statut**:
    - *Version d'HTTP*: Utilisée par le serveur.
    - *Code de statut*: Numéro à trois chiffres (ex: `200 OK`).
    - *Explication textuelle* (optionnelle).
2. **En-tête**: Similaire à la requête, terminé par une ligne vide.
    - *Date*: Timestamp de la réponse.
    - *Server*: Logiciel serveur.
    - *Last-Modified*: Date de dernière modification.
    - Champs MIME: `Content-Encoding`, `Content-Length`, `Content-Type`.
3. **Document MIME (le cas échéant)**: Ressource demandée.
**Codes de statut HTTP (premier chiffre)**:
    - **1xx**: Informatif.
    - **2xx**: Succès (ex: *200 OK*, *201 Created*).
    - **3xx**: Redirection (ex: *301 Moved Permanently*).
    - **4xx**: Erreur côté client (ex: *400 Bad Request*, *401 Unauthorized*, *404 Not
Found*).
    - **5xx**: Erreur côté serveur (ex: *500 Internal Server Error*).
    - *Note*: *418 I'm a teapot* est un code non standard, hérité de *RFC2324*.
#### Analyse d'un échange HTTP (Exemple *neverssl.com*)
- **Client**: `192.168.1.8` (port `49707`).
- **Serveur**: `34.223.124.45` (port `80`).
- **Version HTTP**: `1.1`.
- **Processus**:
1. **Connexion TCP**: Three Way Handshake (SYN, SYN-ACK, ACK).
2. **Requête GET / HTTP/1.1**: Demande la ressource racine.
3. **Réponse HTTP/1.1 200 OK**: Serveur renvoie la page HTML compressée (gzip).
4. **Requête GET /online HTTP/1.1**: Le client demande `/online`.
5. **Réponse HTTP/1.1 301 Moved Permanently**: Le serveur indique que la
ressource est déplacée vers `/online/` (champ `Location`).
6. **Requête GET /online/ HTTP/1.1**: Le client refait la demande avec la nouvelle
URI.
7. **Réponse HTTP/1.1 200 OK**: La ressource est trouvée.
8. **Requête GET /favicon.ico HTTP/1.1**: Le client demande l'icône du site.
9. **Réponse HTTP/1.1 200 OK**: L'icône est fournie.
- **Détails de l'en-tête de requête**: `Host: neverssl.com`, `Accept`, `User-Agent`,
`Accept-Language`, `Accept-Encoding`, `Connection: keep-alive`.
- **Détails de l'en-tête de réponse**: `Date`, `Server`, `Last-Modified`, `Content-
Encoding`, `Content-Length`, `Content-Type`.
#### Évolution d'HTTP
- **Version 0.9 (1989)**:
  - Méthode unique: `GET`.
  - Pas de champs d'en-tête.
  - Réponse uniquement en HTML.
- **Version 1.0 (RFC 1945, 1996)**:
  - Ajout de méthodes, ligne de statut, champs d'en-tête.
  - Supporte d'autres formats que HTML.
  - Manque de standardisation, problèmes d'interopérabilité.
- **Version 1.1 (1997)**:
  - **Connexions persistantes**: Réutilisation des connexions TCP pour plusieurs
requêtes.
  - **Négociation de contenu**: Langage, encodage, type.
  - **Virtual Hosting**: Champ `Host` obligatoire pour héberger plusieurs sites sur
un même serveur.
  - **Pipelining**: Envoi de requêtes multiples sans attendre la réponse. Peu utilisé en
pratique à cause du "Head of line blocking" (réponses dans l'ordre des requêtes).
##### Évolutions d'usage (après HTTP/1.1)
- **HTTPS**:
  - Utilisation du chiffrement (SSL, puis *TLS*) sous HTTP depuis 1994 (Netscape
Navigator).
  - Indispensable pour la sécurité des échanges web.
- **WebDAV (Web-based Distributed Authoring and Versioning)**:
  - Extension d'HTTP (1997) pour l'édition de documents à distance.
  - Fonctionnalités: édition simultanée (verrous), gestion des droits d'accès, gestion
des versions.
  - Méthodes HTTP ajoutées: `COPY`, `LOCK`, `MOVE`.
  - Extensions: *CalDAV* (calendrier), *CardDAV* (contacts), *GroupDAV* (groupes).
- **API REST (Representational State Transfer)**:
  - Modèle d'architecture web pour exposer des ressources via des URI.
  - Utilise les verbes HTTP classiques (`GET`, `PUT`, `POST`, `DELETE`) pour les
actions.
  - Nécessite un code applicatif spécifique.
  - Transmet les informations souvent en *JSON*. Omniprésentes sur le Web.
- **HTTP/2 (2015)**:
  - Basé sur le protocole expérimental *SPDY* de Google.
  - Objectif: Améliorer les performances dues à la complexité croissante des pages
web.
  - **Spécificités**:
    - **Encodage binaire**: Moins verbeux que le format textuel.
    - **Multiplexage des requêtes**: Plusieurs requêtes/réponses en parallèle sur
une même connexion TCP, sans contrainte d'ordonnancement (résout le "Head of line
blocking" de HTTP/1.1 pipelining).
    - **Compression des en-têtes**.
    - **SERVER PUSH (fonctionnalité dépréciée)**: Serveur envoie des ressources
avant la demande du client. Peu utilisé, retiré de Chrome en 2022.
  - **Adoption**: Rapide, car rétrocompatible avec HTTP/1.1 si non supporté.
- **QUIC et HTTP/3**:
  - **Problème**: Performances plafonnent en HTTP/2 à cause de TCP (blocage lors
de pertes de paquets).
  - **QUIC**: Protocole de Google, implémenté sur *UDP*, offrant fiabilité avec de
meilleures performances que TCP.
    - Évite le handshake TCP.
    - Évite le blocage lors des retransmissions.
  - **HTTP/3 (2018)**: Version d'HTTP basée sur QUIC.
    - Utilisation sur *UDP* et *QUIC* pour performances accrues.
    - *TLS* intégré à QUIC, réduisant le temps d'établissement de connexion.
    - Maintien de la connexion et transfert même en cas de changement de réseau.
  - **Pile protocolaire**:
    - *HTTP/1.1*: HTTP -> TLS -> TCP -> IP
    - *HTTP/2*: HTTP -> TLS -> TCP -> IP
    - *HTTP/3*: HTTP -> QUIC (intégrant TLS) -> UDP -> IP
### Les serveurs Web
- **Rôle**: Stocker des documents, recevoir/analyser des requêtes HTTP, générer/
récupérer des documents, envoyer des réponses.
- **Logiciels serveurs populaires**: Apache (historique), Microsoft IIS, nginx.
- **Fonctionnalités supplémentaires des serveurs modernes**:
  - **Applications dynamiques**:
    - Génèrent du contenu à la volée en fonction du contexte de la requête (ex:
Node.js, interaction avec bases de données).
    - Contraste avec le web "statique" original.
  - **Chiffrement (HTTPS)**:
    - Authentification via certificats.
    - Chiffrement des communications HTTP (TLS).
  - **Compression**:
    - Réduit la taille des données (ex: gzip).
    - Client indique les algorithmes supportés (`Accept-Encoding`).
  - **Authentification**:
    - Contrôle d'accès aux ressources.
    - Souvent via *cookies*: serveur envoie `Set-Cookie`, client le renvoie avec
chaque requête (`Cookie`).
    - Complexité d'une implémentation sécurisée.
  - **Virtual Hosting**:
    - Héberger plusieurs sites sur un même serveur.
    - Types:
      - **Par IP**: Chaque site a une IP dédiée. Inconvénient: consomme des
adresses IP.
      - **Par port**: Chaque site a un port TCP dédié. Inconvénient: URI non
standard (ex: `site.com:8080`).
      - **Par nom**: Le plus souple. Les sites ont des noms d'hôtes différents
pointant vers la même IP. Le serveur utilise le champ `Host` de la requête HTTP
(obligatoire depuis HTTP/1.1) pour identifier le site.
##### Configuration du Virtual Hosting sur Apache
- **Exemple de configuration Apache (par nom)**:
```apache
Listen 80
<VirtualHost *:80>
   DocumentRoot "/www/example1"
   ServerName www.example1.com
   # Autres directives ici
</VirtualHost>

<VirtualHost *:80>
   DocumentRoot "/www/example2"
   ServerName www.example2.com
   # Autres directives ici
</VirtualHost>
```
- **Directives clés**:
  - `Listen 80`: Apache écoute sur le port TCP 80.
  - `<VirtualHost *:80> ... </VirtualHost>`: Sections définissant un comportement
spécifique pour un site.
  - `DocumentRoot`: Répertoire des fichiers du site.
  - `ServerName`: Nom d'hôte du Virtual Host (doit correspondre au champ `Host` de
la requête).
- **Prérequis**: Les noms d'hôtes (`www.example1.com`, `www.example2.com`)
doivent pointer vers l'adresse IP du serveur via des enregistrements DNS (Type `A`).