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
