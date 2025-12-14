# La couche applicative : Le courrier électronique
Le courrier électronique, apparu dans les années 70, a évolué d'un simple échange de
messages texte à un système sophistiqué permettant l'intégration de divers médias via
l'extension MIME. Son architecture implique plusieurs intervenants (clients, serveurs de
transfert, serveurs de stockage) et différents protocoles pour l'envoi et la consultation.
## 3.4. Le courrier électronique
* **Origine**: Années 70, pour courts messages texte.
* **Évolution**: Permet l'échange de médias grâce à l'extension **MIME**.
* **Éléments principaux**:
  * **Format**: Défini et standardisé pour compatibilité entre clients et serveurs.
  * **Protocole principal**: **SMTP** (Simple Mail Transfer Protocol) pour le
transfert.
* **Architecture**:
  * Différents interlocuteurs (client, serveurs de transfert, serveur de destination).
  * Nécessite un mécanisme de stockage (**boîte mail**) car le destinataire n'est pas
toujours connecté.
  * Protocoles de récupération: **POP** (Post Office Protocol) ou **IMAP** (Internet
Message Access Protocol).
* **Référence globale**: L'architecture de messagerie Internet est décrite dans le
**RFC 5598**.
## Format d’un message électronique
Un message électronique est structuré de manière similaire au courrier postal.
### En-tête et corps du message
* **Structure**: Comprend un **en-tête** et un **corps du message**.
* **En-tête**: Contient des métadonnées du message.
  * **Champs obligatoires**:
    * Adresse email de l'expéditeur (ex: `From: Bob Smith
<Bob@machine.example>`)
    * Date de l'expédition (ex: `Date: Mon, 8 Mar 2010 19:55:06 -0600`)
  * **Autres champs importants**:
    * Adresse email du ou des destinataires (ex: `To: Alice Doe
<alice@example.net>, Alice Smith <Alice@machine.example>`)
    * Sujet de l'email (ex: `Subject: Hello`)
    * `Return-Path`
    * `Received`: Informations sur les serveurs de transit (DNS, IP, logiciel).
    * `Cc`: Copie carbone.
    * `Message-ID`: Identifiant unique du message, utile pour les réponses.
    * `Reply-To`
    * `MIME-Version`
    * `Content-Type`
    * `X-Mailer`
  * **Séparation**: L'en-tête se termine par une ligne vide (`<CR><LF>`).
* **Corps du message**: Contient le contenu principal.
  * Historiquement: Seuls les caractères **ASCII-US** (codes 0 à 127) étaient
autorisés.
  * Évolution: Grâce à MIME, permet divers jeux de caractères et types de contenu.
* **Références pour en-têtes**: **RFC 5321** et **RFC 5322**.
### MIME (Multi-purpose Internet Mail Extensions)
* **Objectif**: Étendre le format de base du courrier électronique pour supporter:
  * N'importe quel ensemble de caractères.
  * Pièces jointes de toutes sortes.
* **Usage étendu**: Également utilisé dans d'autres protocoles comme **HTTP**
pour définir les types de fichiers.
* **Champs d'en-têtes MIME supplémentaires**:
  * `MIME-Version`: Indique que le contenu est formaté avec MIME (typ. `1.0`).
  * `Content-Type`: Indique le type et sous-type du contenu.
    * Exemples: `text/plain`, `text/html`, `img/png`, `application/pdf`.
    * Attribut `charset` pour les données textuelles (ex: `Content-Type: text/plain;
charset=utf-8`).
    * Type `multipart`: Indique un contenu en plusieurs parties.
      * **`multipart/mixed`**: Parties de types différents (ex: texte principal +
pièce jointe PDF). Nécessite un attribut `boundary=` pour séparer les parties.
      * **`multipart/alternative`**: Plusieurs versions du même contenu dans des
formats différents (ex: texte brut et HTML), permettant au client de choisir.
  * `Content-Transfer-Encoding`: Spécifie l'encodage de transfert (ex: `7bit`,
`base64`).
  * `Content-Disposition`: Informations sur la pièce jointe, incluant son nom de fichier
(ex: `attachment; filename="exemple.pdf"`).
#### Exemple de structure MIME
```
From: exemple@domaine.com
To: destinataire@domaine.com
Subject: Exemple d'email multipart avec pièce jointe
MIME-Version: 1.0
Content-Type: multipart/mixed; boundary="boundary-mixed"

--boundary-mixed
Content-Type: multipart/alternative; boundary="boundary-alternative"

--boundary-alternative
Content-Type: text/plain; charset="utf-8"
Content-Transfer-Encoding: 7bit

Bonjour,
Ceci est un exemple d'email avec une partie texte (brut et html) ainsi qu'une pièce
jointe.

--boundary-alternative
Content-Type: text/html; charset="utf-8"
Content-Transfer-Encoding: 7bit

<html>
  <body>
    <p>Bonjour,</p>
    <p>Ceci est un exemple d'email avec une partie texte (brut et <strong>html</
strong>) ainsi qu'une pièce jointe.</p>
  </body>
</html>

--boundary-alternative--

--boundary-mixed
Content-Type: application/pdf
Content-Disposition: attachment; filename="exemple.pdf"
Content-Transfer-Encoding: base64

JVBERi0xLjUKJcTl8uXrp/
Og0MTGCjQgMCBvYmoKPDwvTGluZWFyaXplZCAxL0wgMTEyMTIvTiAxL1R5
cGUgL0NhdGFsb2cvUGFnZXMgNSAwIFI+PgplbmRvYmoKNiAwIG9iago8PC9Db250ZW50cy
A3IDAgUi9U
eXBlIC9QYWdlPj4KZW5kb2JqCjcgMCBvYmoKPDwvTGVuZ3RoIDEzPj4Kc3RyZWFtCkJUWC
BXZWxjb21l
IHRvIHRoZSB3b3JsZCBvZiBQSURGCmVuZHN0cmVhbQplbmRvYmoK...
--boundary-mixed--
```
## Etapes d’un échange d’email
1. **Rédaction par MUA**: L'utilisateur rédige un mail avec un **MUA** (Mail User
Agent), un client mail (logiciel lourd ou Webmail).
2. **Envoi au MTA de l'expéditeur**: Le MUA de l'expéditeur contacte le **MTA** (Mail
Transfer Agent) de son domaine et transfère le mail via **SMTP**.
3. **Relais inter-MTA**:
  * Le MTA de l'expéditeur identifie le domaine du destinataire.
  * Il utilise **DNS** (requêtes `MX` puis `A`) pour trouver l'adresse IP du MTA du
domaine destinataire.
  * Le mail est relayé vers le MTA destinataire via **SMTP**.
4. **Stockage en boîte mail**: Le MTA destinataire identifie la boîte mail de l'utilisateur
sur son serveur (format `mbox` ou `Maildir`) et y stocke le message.
5. **Consultation par MUA du destinataire**: L'utilisateur destinataire se connecte à son
MUA, qui utilise un protocole de récupération de mail (**POP** ou **IMAP**) pour
consulter les messages stockés.
## Protocoles
Les protocoles mail utilisent des commandes textuelles et fonctionnent en mode
**Client/Serveur**. Ils s'appuient sur **TCP** pour la fiabilité et sont souvent sécurisés
via **TLS**.
### SMTP (Simple Mail Transfer Protocol)
* **Définition**: Défini dans le **RFC 5321**.
* **Rôle**: Acheminer le courrier depuis un MUA vers un MTA, puis de MTA en MTA
jusqu'au serveur de destination.
* **Transport**: Utilise **TCP** (port standard **25**, d'autres ports pour versions
sécurisées).
* **Fonctionnement**: Échange de commandes/réponses textuelles ASCII
(`<CR><LF>`).
* **Commandes principales**:
  * `HELO`/`EHLO <client name or IP>`: Initialisation, identification du client.
`EHLO` permet la négociation d'extensions.
  * `MAIL FROM: <src mail address>`: Début d'envoi d'un email, spécifie l'expéditeur.
  * `RCPT TO: <dst mail address>`: Spécifie un destinataire (peut être répété).
  * `DATA`: Indique le début du transfert du corps du message. La fin est signalée par
une ligne contenant un point unique (`<CR><LF>.<CR><LF>`).
  * `QUIT`: Termine la conversation SMTP et la connexion TCP.
  * Autres commandes: `VRFY` (vérifier adresse), `EXPN` (valider liste de diffusion).
* **Codes de réponse**: Numériques, premier chiffre indique le type:
  * `2XX`: Réponse positive.
  * `3XX`: Commande acceptée, attente d'informations supplémentaires.
  * `4XX`: Problème temporaire, réessayer plus tard.
  * `5XX`: Problème permanent, ne pas répéter la commande.
#### Exemple d'échange SMTP
```
# Début de la conversation SMTP
S: 220 smtp.example.com ESMTP MTA information
C: EHLO mta.example.org
S: 250 Hello mta.example.org, glad to meet you

# Déclenchement du transfert d'un message
C: MAIL FROM:<alice@example.org>
S: 250 Ok
C: RCPT TO:<bob@example.com>
S: 250 Ok
C: DATA
S: 354 End data with <CR><LF>.<CR><LF>

# Transfert du message proprement dit
C: From: "Alice Doe" <alice@example.org>
C: To: Bob Smith <bob@example.com>
C: Date: Mon, 9 Mar 2010 18:22:32 +0100
C: Subject: Hello
C:
C: Hello Bob
C: Ceci est un message contenant 4 lignes de textes.
C: Bien à toi,
C: Alice
C: .
S: 250 Ok: queued as 12345

# Fin de la conversation SMTP
C: QUIT
S: 221 Bye
```
### IMAP/POP
Protocoles pour la récupération des emails depuis le serveur vers le client MUA. Ils
utilisent **TCP** (POP: port **110**, IMAP: port **143** en non-sécurisé).
* **POP (Post Office Protocol)**:
  * **Orienté téléchargement**: Conçu pour récupérer les messages du serveur et les
stocker sur le poste client.
  * **Comportement par défaut**: Supprime les messages du serveur après
téléchargement.
  * **Usage actuel**: Moins utilisé à cause de l'utilisation de multiples terminaux,
préférant un stockage centralisé sur le serveur.
* **IMAP (Internet Message Access Protocol)**:
  * **Orienté consultation**: Conçu pour consulter les messages tout en les gardant
par défaut sur le serveur.
  * **Avantages**: Plus pratique pour les utilisateurs multi-terminaux, centralise la
gestion des emails.
  * **Fonctionnalités avancées**:
  * Gestion de différents dossiers sur le serveur.
  * Multiples statuts pour les messages (lu, non lu, marqué).
  * Recherche dans la boîte mail.
* **Tendance**: **IMAP** est de plus en plus privilégié par rapport à POP, et les
clients lourds sont concurrencés par les **Webmails** (GMail, Outlook365).
#### Exemple d'échange IMAP
```
C: A001 LOGIN username@example.com password123
S: A001 OK LOGIN completed

C: A002 SELECT INBOX
S: * 5 EXISTS
S: * 2 RECENT
S: * OK [UIDVALIDITY 3857529045] UIDs valid

S: A002 OK [READ-WRITE] SELECT completed
C: A003 FETCH 1 (FLAGS BODY[HEADER])
S: * 1 FETCH (FLAGS (\Seen) BODY[HEADER] {342} From: sender@example.com
To: username@example.com
Subject: Test Email
Date: Mon, 4 Dec 2023 10:30:00 +0000 )

S: A003 OK FETCH completed
C: A004 LOGOUT
S: * BYE IMAP server signing off
S: A004 OK LOGOUT completed
```
*Note*: L'exemple montre un mot de passe en clair, une pratique à bannir aujourd'hui.