# TP2 — Fiche de renseignement Nmap - Reconnaisance (Munguia Coca, Gaspard)
## Scan addresse des appareils trouvé
| # | Information | Ip | Méthode (outil, commande) |
|---|---|---|---|
| 1 | Port 80/tcp ouvert - Service HTTP : Apache httpd 2.4.69 | 172.21.0.10 | `sudo nmap -sn 172.21.0.0/24` | 
| 2 | Port 22/tcp ouvert - Service SSH : OpenSSH 8.9p1 (Ubuntu) | 172.21.0.11 | `sudo nmap -sn 172.21.0.0/24` | 
| 3 | 6379/tcp Ouvert - Service Redis | 172.21.0.13 | `sudo nmap -sn 172.21.0.0/24` | 
| 4 | Aucun port ouvert sur cette machine | 172.21.0.14 | `sudo nmap -sn 172.21.0.0/24` | 
| 5 | L'interface VM | 172.21.0.1 | `sudo nmap -sn 172.21.0.0/24` |
|---|---|---|---|
| 1 | Port 3306/tcp Ouvert - Service mysql 8.0.43 | 172.22.0.12 | `sudo nmap -sn 172.22.0.0/24` |
| 2 | Port139/tcp et 445/tcp Ouvert - Service netbios-ssn samba 4 | 172.22.0.13 | `sudo nmap -sn 172.22.0.0/24` |
| 3 | Port 161/udp Ouvert - Service sNMP  | 172.22.0.14 | `sudo nmap -sn 172.22.0.0/24` |
| 4 | L'interface VM | 172.22.0.1 | `sudo nmap -sn 172.22.0.0/24` |


Après des scan plus approfondit et des script lancer avec les commandes : `nmap -sC 172.21.0.10,11 && nmap -p6379 --script redis-info 172.21.0.13` Les scripts nous fournissent plusieurs informations. Pour la machine 172.21.0.10, nous obtenons notamment le nom du serveur Web, qui est webserver, ainsi que la présence d'une méthode HTTP considérée comme risquée : TRACE.
Pour le serveur SSH, nous obtenons les algorithmes de chiffrement des clés utilisés, notamment ECDSA et ED25519.
Enfin, pour le serveur Redis, nous récupérons différentes informations sur le service, comme la distribution utilisée et le nombre de clients connectés. Ces informations permettent notamment de confirmer que l'adresse IP 172.21.0.1 ou 172.22.0.1 correspond à l'interface réseau de ma machine virtuelle Kali.


Nous avons effectuer 2 type de scan  `sudo nmap -sS -p22,80 172.21.0.11 && nmap -sT -p22,80 172.21.0.11` 
La principale différence entre ces deux scans réside dans leur méthode de connexion.
Le paramètre -sS effectue un scan TCP SYN. Il envoie un paquet SYN et analyse la réponse du serveur sans établir de connexion TCP complète. Si le port est ouvert, le serveur répond avec un paquet SYN/ACK, auquel Nmap répond généralement par un paquet RST pour interrompre la tentative de connexion.
À l'inverse, -sT effectue un TCP Connect Scan. Il utilise la fonction système connect() pour établir une connexion TCP complète et déterminer si le port est ouvert ou non.
Le scan -sT ne nécessite pas les privilèges root, contrairement au scan -sS, qui les nécessite généralement. De plus, -sS est généralement plus rapide que -sT.
Enfin, les deux types de scans restent détectables par les systèmes de surveillance réseau. 



## Mission 2

1.1
Ici le but va être de voir sur le serveur de partage si on a accès a des doccument et quel doccument sont partagées depuis l'hôte `172.22.0.13` Ainsi on éffectue : `smbclient -L //172.22.0.13 -U '%' -N`
ce scan me montre la liste des doccument publics, ensuite on test si on peut lire ce qu'il y a des ces doccument sans MDP en les testant 1 à 1 Pour /public je reçois un positif on peut en effet accèder au fichiers et dossier et executer des commandes, pour /staff nous avons un accès denied ce qui pourrait dire que pour accèder a staff il faudrait un Mdp et en effet cela ce confirme quand on utilise la commande : `smbclient //172.22.0.13/staff -U 'jdoe%Summer2024!' \ -c 'ls; get staff_roster.txt -` ou ACME nous fournit un compte cela fonctionne (voir screen pour preuves). 

Le problème qu'on ici du coup c'est que des information privée sont accèsible publiqument ce qui pourrait compromettre l'infra de l'entreprise:

Une solution serai d'annalyser les doccument partagées sans mdp et d'identifier lequel contienne des données sensibles qui demande a être cachéeset réserver les doccument interne au utilisateurs autoriées 


1.2
maintenant nous allons travailler sur la machine qui hébèrge la base de données, celle-ci est joignable avec un compte adminisstrateur et la commande : `mysql -h 172.22.0.12 -u root -p'enumR0ot' --skip-ssl`
une fois nous pouvons la parcourir librement:  On peut voir que leur système contient 5 bases de données, Don une base de donnée "employees" Celle-ci contient des données sensibles qu'un fraudeur pourrait utililiser pour envoyer des mail de phishing, Il y a de plus des mdp écris en clair (voir les screens) et des lien vers des portails de connection qui  pourrait contenir des données sensibles.  

On constate aussi que l'entreprise garde une trace de chaque MDP et de chaque login ce qui a terme peut crée des failles de sécuritées. 


1.3 Cisco ENUM-2901
| Information | Resultat | 
|---|---|
| IP | 172.22.0.14 |
| Nom | enum-edge-router-01 |
| Version | Cisco IOS 15.7(3)M3 |
| Uptime | 79 jours |
| Contact | noc@enum.lab |
| Emplacement | Datacenter, Rack 12 |
| sysServices | 78 |

## Flags
| # | Flag | Où | Comment |
|---|---|---|---|



## Le profil de la cible
(qui viser, au nom de qui, quelle adresse, quand, quels détails, quel portail — chaque
ligne sourcée)
## Le phishing kit (mission 6)
(ce qui trahissait le faux portail ; pourquoi le MFA et le gestionnaire de mots de
passe protègent)
## Recommandations pour ACME (3, dont une anti-phishing)
## Une action pour moi
