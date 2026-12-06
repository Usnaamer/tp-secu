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
| 1 | Port 3306/tcp Ouvert - Service mysql 8.0.43 | 172.21.0.12 | `sudo nmap -sn 172.22.0.0/24` |
| 2 | Port139/tcp et 445/tcp Ouvert - Service netbios-ssn samba 4 | 172.21.0.13 | `sudo nmap -sn 172.22.0.0/24` |
| 3 | Port 161/udp Ouvert - Service sNMP  | 172.21.0.14 | `sudo nmap -sn 172.22.0.0/24` |
| 4 | L'interface VM | 172.21.0.1 | `sudo nmap -sn 172.22.0.0/24` |


Après des scan plus approfondit et des script lancer avec les commandes : `nmap -sC 172.21.0.10,11 && nmap -p6379 --script redis-info 172.21.0.13` le script nous donne des info comme le nom du serveur websur la machine 172.21.0.10, qqui est webserver et une méthode flag comme risqué : TRACE, et pour le serveur  SSH nous avons le modèle d'entciption des clefs  ECDSA et ED25519 et pour le client Redis nous avons toutes les information lié a ma machine Kali, comme la distribution et le nombre d'hôte connecter, ce qui confirme bien que 172.21.0.1 ou 172.22.0.1 est mon intervace VM.


Nous avons effectuer 2 type de scan  `sudo nmap -sS -p22,80 172.21.0.11 && nmap -sT -p22,80 172.21.0.11` 
Ici la principale différence c'est la moyen de connection le paramètre sS va établire une liaison SYN ACK sans se connecter au port TCP visé, alors que sT qui est un tcp connect va se connecter au port via un connect() et regarder de là si le port est ouvert ou pas sT ne demande pas les privilège root alors que sS si, et sS est en général plus rapide de sT les2 sont détectable.  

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
