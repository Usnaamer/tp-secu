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
(ce qui trahissait le faux portail ; pourquoi le MFA et le gestionnaire de mots de
passe protègent)
## Recommandations pour ACME (3, dont une anti-phishing)
## Une action pour moi
