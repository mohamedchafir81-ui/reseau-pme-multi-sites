# Réseau d'une PME multi-sites

Projet personnel réalisé sur Cisco Packet Tracer. **Atlas Distribution est une entreprise fictive.**

## Documents

- [Compte rendu](Compte-rendu.pdf) : conception, réalisation, tests, difficultés et limites
- [Présentation du projet](Presentation-projet.pptx) : 12 diapositives animées
- [Cours détaillé](Cours-detaille.pdf) : chaque étape et chaque commande expliquées
- [Cours animé](Presentation-cours.pptx) : 17 diapositives
- [Maquette Packet Tracer](atlas-final.pkt) : version 8.2.2

## 1. Cahier des charges

Atlas Distribution vend et livre des fournitures de bureau. Elle a un siège à Casablanca et deux agences, à Rabat et à Marrakech.

| Besoin | Solution retenue |
|---|---|
| Séparer les services | Un VLAN par service |
| Faire communiquer les services autorisés | Routage inter-VLAN (router-on-a-stick) |
| Relier les trois sites, même si un lien tombe | Trois liaisons WAN en triangle et OSPF |
| Configurer les postes automatiquement | Serveur DHCP au siège et relais DHCP |
| Donner accès à Internet | NAT avec surcharge (PAT) au siège |
| Isoler les visiteurs | VLAN Invités filtré par ACL |
| Administrer les équipements en sécurité | SSH, depuis le VLAN Informatique uniquement |

Limite assumée : l'accès Internet passe uniquement par Casablanca. Si le routeur du siège tombe, les agences perdent Internet.

## 2. Schéma

![Schéma du réseau](schema.svg)

## 3. Matériel (Packet Tracer)

| Équipement | Modèle | Quantité |
|---|---|---|
| Routeurs R-CASA, R-RABAT, R-MARRAKECH | 2911 + module HWIC-2T | 3 |
| Routeur R-FAI (simule Internet) | 2911 | 1 |
| Commutateurs SW-CASA-1, SW-CASA-2, SW-RABAT, SW-MARRAKECH | 2960-24TT | 4 |
| Serveurs SRV-DHCP, SRV-DNS-WEB, SRV-INTERNET | Server-PT | 3 |
| Postes : un par VLAN utilisateur et par site | PC-PT | 8 |

Le module HWIC-2T s'ajoute **routeur éteint**, onglet *Physical*.

## 4. Plan d'adressage

Règle : `10.<site>.<VLAN>.0/24`. L'adresse suffit pour reconnaître le site et le service.

| Site | VLAN | Service | Réseau | Passerelle |
|---|---|---|---|---|
| Casablanca | 10 | Direction | 10.10.10.0/24 | 10.10.10.1 |
| Casablanca | 20 | Commercial | 10.10.20.0/24 | 10.10.20.1 |
| Casablanca | 30 | Informatique | 10.10.30.0/24 | 10.10.30.1 |
| Casablanca | 40 | Serveurs | 10.10.40.0/24 | 10.10.40.1 |
| Casablanca | 50 | Invités | 10.10.50.0/24 | 10.10.50.1 |
| Casablanca | 99 | Gestion | 10.10.99.0/24 | 10.10.99.1 |
| Rabat | 20 | Commercial | 10.20.20.0/24 | 10.20.20.1 |
| Rabat | 50 | Invités | 10.20.50.0/24 | 10.20.50.1 |
| Rabat | 99 | Gestion | 10.20.99.0/24 | 10.20.99.1 |
| Marrakech | 20 | Commercial | 10.30.20.0/24 | 10.30.20.1 |
| Marrakech | 60 | Logistique | 10.30.60.0/24 | 10.30.60.1 |
| Marrakech | 99 | Gestion | 10.30.99.0/24 | 10.30.99.1 |

Dans chaque réseau utilisateur : `.1` passerelle, `.2` à `.99` adresses fixes, `.100` à `.199` DHCP.

### Liaisons entre routeurs

| Liaison | Réseau | Première extrémité | Seconde extrémité |
|---|---|---|---|
| WAN 1 | 10.255.0.0/30 | R-CASA S0/0/0 : 10.255.0.1 | R-RABAT S0/0/0 : 10.255.0.2 |
| WAN 2 | 10.255.0.4/30 | R-CASA S0/0/1 : 10.255.0.5 | R-MARRAKECH S0/0/0 : 10.255.0.6 |
| WAN 3 | 10.255.0.8/30 | R-RABAT S0/0/1 : 10.255.0.9 | R-MARRAKECH S0/0/1 : 10.255.0.10 |
| Internet | 203.0.113.0/30 | R-FAI G0/0 : 203.0.113.1 | R-CASA G0/1 : 203.0.113.2 |

### Adresses fixes

| Équipement | Adresse |
|---|---|
| SRV-DHCP | 10.10.40.10 |
| SRV-DNS-WEB | 10.10.40.20 |
| SW-CASA-1 / SW-CASA-2 | 10.10.99.11 / 10.10.99.12 |
| SW-RABAT | 10.20.99.11 |
| SW-MARRAKECH | 10.30.99.11 |
| R-FAI G0/1 | 198.51.100.1/24 |
| SRV-INTERNET | 198.51.100.10/24 |

## 5. Branchements

| De | Vers | Type |
|---|---|---|
| R-CASA G0/0 | SW-CASA-1 G0/1 | Trunk |
| SW-CASA-1 G0/2 | SW-CASA-2 G0/1 | Trunk |
| R-RABAT G0/0 | SW-RABAT G0/1 | Trunk |
| R-MARRAKECH G0/0 | SW-MARRAKECH G0/1 | Trunk |
| R-FAI G0/1 | SRV-INTERNET | Routé |

| Commutateur | Ports d'accès |
|---|---|
| SW-CASA-1 | Fa0/1-10 : VLAN 10 ; Fa0/11-20 : VLAN 20 |
| SW-CASA-2 | Fa0/1-8 : VLAN 30 ; Fa0/9-14 : VLAN 40 ; Fa0/15-20 : VLAN 50 |
| SW-RABAT | Fa0/1-12 : VLAN 20 ; Fa0/13-20 : VLAN 50 |
| SW-MARRAKECH | Fa0/1-10 : VLAN 20 ; Fa0/11-20 : VLAN 60 |

Les ports Fa0/21-24 sont désactivés. Le VLAN 999, vide, sert de VLAN natif sur les trunks.

## 6. Règles d'accès

| Source | Serveurs | Autres services | Gestion (SSH) | Internet |
|---|---|---|---|---|
| Informatique | Oui | Oui | Oui | Oui |
| Direction, Commercial, Logistique | Oui | Oui | Non | Oui |
| Invités | DHCP et DNS uniquement | Non | Non | Oui |

## 7. Étapes de réalisation

- [x] **1. Topologie** : placer, nommer et câbler les équipements
- [x] **2. VLAN et trunks** sur les quatre commutateurs
- [x] **3. Routage inter-VLAN** sur chaque site
- [x] **4. Liaisons WAN et OSPF** (aire 0)
- [x] **5. DHCP et DNS**
- [x] **6. Internet** : route par défaut et PAT
- [x] **7. Sécurité** : SSH, ACL, ports inutilisés
- [x] **8. Tests, captures et mise en ligne sur GitHub**

## 8. Tests de validation

| N° | Test | Résultat attendu | Obtenu |
|---|---|---|---|
| 1 | PC Commercial de Casablanca : `ipconfig` | Adresse en 10.10.20.100-199 | Conforme : 10.10.20.100 |
| 2 | PC Commercial de Rabat : `ipconfig` | Adresse en 10.20.20.100-199 | Conforme : 10.20.20.100 |
| 3 | Ping PC Direction vers PC Logistique | Réussi | Réussi, 4/4 |
| 4 | Ping PC Commercial de Rabat vers 198.51.100.10 | Réussi | Réussi, 4/4 |
| 5 | Ping PC Invité vers 198.51.100.10 | Réussi | Réussi, 4/4 |
| 6 | Ping PC Invité vers PC Direction | Bloqué | Bloqué par 10.10.50.1, 0/4 |
| 7 | SSH vers SW-RABAT depuis le VLAN Informatique | Réussi | Réussi |
| 8 | SSH vers SW-RABAT depuis le VLAN Commercial | Bloqué | Refusé, alors que le ping répond 4/4 |
| 9 | Couper WAN 1, puis ping Rabat vers Casablanca | Réussi via Marrakech | Réussi via 10.255.0.10 (R-MARRAKECH), 3/4 : premier paquet perdu |

Les captures correspondantes sont dans le dossier [captures](captures/).
