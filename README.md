# Architecture MPLS L3VPN & BGP Multi-Sites (MP-iBGP / eBGP) — Automatisation Ansible

Ce dépôt présente la conception, le déploiement et l'automatisation avec **Ansible** d'une architecture **MPLS L3VPN** (`AS 65000`) reposant sur **MP-iBGP (VPNv4)** et **eBGP (PE ↔ CE)** pour interconnecter trois agences distantes (**Rabat**, **Tanger** et **Casablanca**), avec un plan de gestion Out-of-Band (OOB) centralisé depuis `admin-othman` et une validation des flux via **Wireshark**.

![Architecture MPLS L3VPN Multi-Sites](images/architecture.png)

## 1. Architecture & Sites

| Zone / Site | AS BGP | Routeur PE | Routeur CE | Lien PE ↔ CE | Réseaux internes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Backbone MPLS** | `65000` | `PE1`, `PE2`, `PE3` | — | — | `10.1.x.0/30`, `10.2.x.0/30` |
| **Agence Rabat** | `65001` | `PE1` | `CE-RBT` | `172.16.1.0/30` | `10.0.12.0/30`, `10.0.13.0/30`, `10.0.23.0/30` |
| **Agence Tanger** | `65002` | `PE2` | `CE-TNG` | `172.16.2.0/30` | `10.0.31.0/30`, `10.0.32.0/30`, `10.0.34.0/30` |
| **Agence Casablanca** | `65003` | `PE3` | `CE-CASA` | `172.16.3.0/30` | `10.0.21.0/30`, `10.0.22.0/30`, `10.0.24.0/30` |
| **Management (OOB)** | — | Connecté à `P1` (`e1/0`) | — | — | `192.168.99.0/24` |

## 2. Protocoles & Design Réseau

* **Underlay Backbone (`AS 65000`) :** OSPF global + **MPLS / LDP**.
* **Control Plane VPN :** `VRF CLIENT_A` et **MP-iBGP (VPNv4)** entre `PE1`, `PE2` et `PE3`.
* **PE ↔ CE :** Sessions **eBGP** (`65001`, `65002`, `65003`).
* **LAN Agences :** `OSPF 1` isolé par agence avec redistribution `OSPF ↔ BGP` sur chaque `CE`.
* **Management (Route Leaking) :** Routes statiques en table globale sur les PE redistribuées dans l'OSPF backbone pour l'accès SSH/Ansible depuis `admin-othman`.

## 3. Structure du Dépôt

* `ansible/` : Playbooks Ansible + `hosts.ini.example`.
* `backups/` : Sauvegardes des configurations des routeurs.
* `images/` : Schéma d'architecture et captures de validation.

## 4. Validation Wireshark (MPLS L3VPN)
### Analyse du Data Plane (Label Stack MPLS)

Capture effectuée sur le lien **PE3 ↔ P3** lors d'un ping ICMP entre `10.0.21.2` et `10.20.3.1`, mettant en évidence l'empilement des labels MPLS (Label Stack) :
- **Label de transport (LDP) :** `36` (`S = 0`, Bottom of Stack = 0)
- **Label VPN (MP-iBGP) :** `44` (`S = 1`, Bottom of Stack = 1)
- **EtherType :** `0x8847` (*MPLS label switched packet*)

![Capture Wireshark MPLS L3VPN](images/wireshark-mpls.png)

### Analyse du Control Plane (MP-iBGP VPNv4)

Capture d'un message **`BGP UPDATE`** échangé sur le port TCP `179` entre `10.10.10.1` (PE1) et `10.10.10.3` (PE3), confirmant la signalisation MP-iBGP :
- **`MP_REACH_NLRI`** : transport des préfixes VPNv4 et des labels VPN associés.
- **`EXTENDED_COMMUNITIES` (`Route Target: 65000:100`)** : contrôle de l'import/export des routes dans la VRF `CLIENT_A`.
- **`LOCAL_PREF` :** `100` (attribut iBGP).

![Capture Wireshark MP-iBGP VPNv4](images/wireshark-mpbgp.png)

### Analyse du Peering PE ↔ CE (eBGP)

Capture d'un message **`BGP UPDATE`** entre `172.16.3.1` (PE3, `AS 65000`) et `172.16.3.2` (CE-CASA, `AS 65003`), confirmant le fonctionnement d'eBGP :
- **`TTL = 1`** : comportement par défaut d'eBGP entre voisins directement connectés.
- **`AS_PATH : 65000`** : ajout de l'AS du backbone MPLS lors de l'annonce vers le routeur client.
- **`NLRI` (`172.16.3.0/30`) & `NEXT_HOP` (`172.16.3.1`)** : échange de préfixes IPv4 unicast standard (sans label MPLS).

![Capture Wireshark eBGP PE-CE](images/wireshark-ebgp.png)
