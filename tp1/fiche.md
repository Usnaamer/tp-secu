# TP1 — Fiche de renseignement ACME-BE (Munguia Coca, Gaspard)
## Trouvailles
| # | Information | Source (page / fichier) | Méthode (outil, commande) | Fuite volontaire ? |
|---|---|---|---|---|
| 1 | Jean Lefevre - CEO | equipe.html | Chercher sur le site| oui |
| 2 | Sophie Maes - Responsable IT - s.maes@acme-be.example | equipe.html | Chercher sur le site | oui |
| 3 | Karim Haddad - Developpeur - k.haddad@acme-be.example | equipe.html | Chercher sur le site| oui |
| 4 | Format des adresses : premiere lettre du prenom, point, nom, @acme-be.example | equipe.html | Chercher sur le site | oui |
| 5 | Factures fournisseurs : service comptabilite (Nadia Peeters) - factures@acme-be.example.| contact.html | Chercher sur le site | oui |
| 6 | Paiements traites chaque vendredi. | contact.html | Chercher sur le site | oui |
| 7 | s.maes Créatrice de l'image pour la réunion 2024 | 2024-reunion.jpg   | Exiftool | non |
| 8 | Centre-ville / campus de l'UCLouvain à Louvain-la-Neuve (code postal 1348) | siege.jpg  | Exiftool | non |
| 9 | m.vandenberghe est le seul emploie qui ne vigure pas sur le site | procedure-vpn.docx  | Exiftool | non |


## Flags
| # | Flag | Où | Comment |
|---|---|---|---|
| 1 | Adresse du siège : `ACME{exif_garde_tout}` Centre-ville / campus de l'UCLouvain à Louvain-la-Neuve (code postal 1348) fait par Sophie Maes a 8h47 en 2025 | Dans l'image du siege.jpg | exiftool |
| 2 | Procédure VPN ACME créée et modifiée par m.vandenberghe le 14/03/2025 à 09h12 UTC | Dans les métadonnées de `procedure-vpn.docx` | `exiftool procedure-vpn.docx` |
| 3 | On peut voir des donnée sensibles ainsi que l'architecture du network et d'autres données ssur la photo de la réunion  | 2024-reunion.jpg  | yeux |
| 4 | Fichier fourni ou créé/modifié par Claude, sans date de création indiquée | Dans les métadonnées C2PA et les données après le PNG de `logo.png` | `exiftool logo.png` |
| 5 | Réseau Wi-Fi ACME-Guest, mot de passe : `ACME{qr_code_scanne}`. Auteur et date inconnus | Dans le QR code de `qr.png` | `zbarimg qr.png` |
| 6 | Flag : `ACME{pdf_metadata_auteur}`. Auteur : j.lefevre. Date de création non renseignée | Dans les métadonnées du PDF `rapport-2025.pdf`, champ Keywords | `exiftool rapport-2025.pdf` |
| 7 | `ACME{binwalk_zip_planque}` | secret.txt | binwalk puis unzip dans logo.png |
| 8 | `ACME{base64_facile_a_lire}` | note.txt | `echo QUNNRXtiYXNlNjRfZmFjaWxlX2FfbGlyZX0= base64 -d` |
| 9 | `ACME{html_source_oublie}` | page web | F12 et voir le code source de la page d'acceuil|
| 10| `ACME{robots_cache_le_backup}` | test le lien source | recherche |


## Le profil de la cible

### 1. Qui cibler ?
- **Service :** Comptabilité
- **Contact :** Nadia Peeters
- **Adresse :** factures@acme-be.example
- **Source :** `contact.html`

### 2. Au nom de qui ?
- **Expéditeur :** Le CEO de l'entreprise.
- **Contexte :** Le CEO est en déplacement du 17 au 20 novembre.
- **Source :** `blog.html`

### 3. Quelle adresse utiliser ?
- **Adresse e-mail :** j.Lefevre@acme-be.example
- **Source :** `equipe.html`

### 4. Quand envoyer le message ?
- **Jour :** Vendredi.
- **Justification :** Le service comptabilité effectue les paiements ce jour-là.
- **Source :** `contact.html`

### 5. Quels détails mentionner ?
Faire référence à l'un des projets actuellement en cours :
- La migration du VPN.
- Le site e-commerce actuellement en cours de fabrication.

**Sources :**
- `procedure-vpn.docx`
- `rapport-2025.pdf`

### 6. Quel portail utiliser ?
- **Portail :** Le portail de connexion.
- **Source :** `webmail.html`


## Le phishing kit (mission 6)

Le détail qui trahissait la fausse page était l’URL dans la barre d’adresse du navigateur : elle ne correspondait pas à l’adresse officielle du site, même si la page lui ressemblait parfaitement.

La double authentification (MFA) réduit fortement l’intérêt de cette attaque car le mot de passe seul ne suffit plus pour accéder au compte. L'attaquant doit également obtenir un deuxième facteur d'authentification (code, notification ou clé de sécurité).

Un gestionnaire de mots de passe protège presque automatiquement car il reconnaît le véritable nom de domaine du site. Il ne propose pas de remplir les identifiants sur une fausse page dont l'adresse est différente. Cela évite donc de transmettre ses identifiants à un site frauduleux.


## Recommandations pour ACME (3, dont une anti-phishing)

### 1. Nettoyer les métadonnées avant toute publication de fichier

**Constat :** l'adresse du siège était visible dans les métadonnées GPS de `siege.jpg`, l'auteur et la date de création dans `procedure-vpn.docx`, l'auteur dans `rapport-2025.pdf`, et des données sensibles étaient visibles directement dans `2024-reunion.jpg`.

**Recommandation :** systématiser l'usage de `mat2` (ou un outil équivalent) sur tout document ou photo avant publication sur le site. Mettre en place une procédure interne : aucun fichier n'est mis en ligne sans être passé par cet outil au préalable.

### 2. Sécuriser le portail de connexion (anti-phishing)

**Constat :** le portail `login.php` / `webmail.html` transmet actuellement les identifiants en clair, sans HTTPS ni MFA, en attendant une migration VPN qui n'a pas encore eu lieu.

**Recommandation :** activer HTTPS immédiatement, sans attendre la migration VPN, et mettre en place une authentification à plusieurs facteurs (MFA) sur ce portail. Même si un employé se fait piéger par une fausse page de connexion (comme démontré en mission 6 avec SET), un identifiant volé seul ne suffirait alors plus à se connecter.

### 3. Imposer une double validation humaine pour tout virement

**Constat :** le nom du responsable comptabilité (Nadia Peeters), le jour fixe des paiements (vendredi) et l'absence du CEO (17-20 novembre) sont déductibles des informations publiées.

**Recommandation :** quel que soit l'expéditeur apparent d'une demande de virement, même « urgente et confidentielle » et semblant venir du CEO, exiger une confirmation par un canal différent (appel téléphonique à un numéro déjà connu, jamais celui indiqué dans l'e-mail) avant tout paiement. C'est la mesure la plus simple et la moins coûteuse : elle casse l'attaque même si le fraudeur a réussi toute sa reconnaissance.


## Une action pour moi
