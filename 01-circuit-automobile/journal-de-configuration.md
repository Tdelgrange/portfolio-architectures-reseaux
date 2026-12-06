# Journal de configuration — Circuit Racing Avignon

## 1. Informations générales

- **Projet :** Circuit Racing Avignon (CRA)
- **Environnement :** Cisco Packet Tracer
- **Phase actuelle :** Configuration initiale du réseau local
- **Statut :** En cours

## 2. Configuration des équipements réseau

### Routeur R1

- Modèle : Cisco 2911
- Nom d'hôte : R1
- Adresse IP : `192.168.1.1/24`
- Interface LAN : GigabitEthernet0/0
- Interface activée avec `no shutdown`
- Configuration sauvegardée.

### Switch SW1

- Modèle : Cisco 2960
- Nom d'hôte : SW1
- Interface VLAN 1 : `192.168.1.2/24`
- Passerelle par défaut : `192.168.1.1`
- Configuration sauvegardée.

### Switch SW2

- Modèle : Cisco 2960
- Nom d'hôte : SW2
- Interface VLAN 1 : `192.168.1.3/24`
- Passerelle par défaut : `192.168.1.1`
- Configuration sauvegardée.

## 3. Configuration des serveurs

### SRV1 — Serveur central

- Adresse IP : `192.168.1.10/24`
- Passerelle : `192.168.1.1`
- Serveur DNS : `192.168.1.10`
- Service DNS activé.
- Service DHCP configuré.

Enregistrements DNS :

| Nom DNS          | Adresse IP     |
| ---------------- | -------------- |
| `srv1.cra.local` | `192.168.1.10` |
| `srv2.cra.local` | `192.168.1.20` |

### SRV2 — Serveur de chronométrage

- Adresse IP : `192.168.1.20/24`
- Passerelle : `192.168.1.1`
- Serveur DNS : `192.168.1.10`

## 4. Configuration DHCP

Service DHCP hébergé sur SRV1.

Paramètres du pool :

| Paramètre                     | Valeur          |
| ----------------------------- | --------------- |
| Nom du pool                   | `serverPool`    |
| Passerelle                    | `192.168.1.1`   |
| Serveur DNS                   | `192.168.1.10`  |
| Première adresse              | `192.168.1.100` |
| Masque                        | `255.255.255.0` |
| Nombre maximal d'utilisateurs | `50`            |

Le pool par défaut a été configuré avec les paramètres du réseau CRA.

## 5. Tests réalisés

Les tests suivants ont été effectués et validés :

- Communication IP entre le routeur et les switches.
- Communication IP entre les deux serveurs.
- Communication entre les serveurs et les équipements réseau.
- Résolution DNS de `srv1.cra.local`.
- Résolution DNS de `srv2.cra.local`.
- Attribution automatique des paramètres IP par DHCP.
- Tests de connectivité depuis les postes clients.
- Tests depuis les équipements connectés aux deux switches.

## 6. Difficultés rencontrées et solutions

### Problème 1 — Résolution DNS de SRV2

**Symptôme :** certains équipements ne parvenaient pas à résoudre `srv2.cra.local`.

**Cause :** l'enregistrement DNS de SRV2 avait été configuré sur SRV2 au lieu du serveur DNS central SRV1.

**Solution :** ajout des deux enregistrements DNS sur SRV1.

**Résultat :** résolution DNS fonctionnelle.

### Problème 2 — Mauvaise attribution DHCP

**Symptôme :** certains postes recevaient une adresse IP inattendue.

**Cause :** présence d'un pool DHCP par défaut avec des paramètres incorrects.

**Solution :** configuration du pool DHCP avec les paramètres du réseau CRA.

**Résultat :** les postes clients reçoivent les paramètres attendus.

## 7. Éléments restant à réaliser

- Créer les VLAN.
- Configurer le routage inter-VLAN.
- Mettre en place les règles de sécurité entre les VLAN.
- Configurer le réseau Wi-Fi visiteurs.
- Effectuer les tests de sécurité et de connectivité.
- Ajouter Internet simulé dans une deuxième phase.




## Phase 2 — Segmentation du réseau et routage inter-VLAN

### 1. Objectif

Cette phase avait pour objectif de faire évoluer l'architecture réseau initiale, qui reposait sur un réseau unique `192.168.1.0/24`, vers une architecture segmentée en plusieurs VLAN.

Cette segmentation permet de séparer les différents services de l'entreprise, d'améliorer l'organisation du réseau et de préparer la mise en place de politiques de sécurité.

### 2. Création des VLAN

Six VLAN ont été créés sur les deux commutateurs Cisco Catalyst 2960.

| VLAN | Nom | Réseau IP | Passerelle |
|---|---|---|---|
| 10 | ADMINISTRATION | 192.168.10.0/24 | 192.168.10.1 |
| 20 | DIRECTION | 192.168.20.0/24 | 192.168.20.1 |
| 30 | TECHNIQUE | 192.168.30.0/24 | 192.168.30.1 |
| 40 | VISITEURS | 192.168.40.0/24 | 192.168.40.1 |
| 50 | SERVEURS | 192.168.50.0/24 | 192.168.50.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |

Les ports des commutateurs ont ensuite été affectés aux VLAN correspondants selon les équipements connectés.

### 3. Configuration du routage inter-VLAN

Le routage inter-VLAN a été mis en place sur le routeur R1 selon la méthode Router-on-a-Stick.

L'interface physique GigabitEthernet0/0 est utilisée comme liaison trunk vers SW1.

L'ancienne adresse IP `192.168.1.1` a été retirée de cette interface physique. Six sous-interfaces ont ensuite été créées :

| Sous-interface | VLAN | Adresse IP |
|---|---|---|
| Gi0/0.10 | 10 | 192.168.10.1 |
| Gi0/0.20 | 20 | 192.168.20.1 |
| Gi0/0.30 | 30 | 192.168.30.1 |
| Gi0/0.40 | 40 | 192.168.40.1 |
| Gi0/0.50 | 50 | 192.168.50.1 |
| Gi0/0.99 | 99 | 192.168.99.1 |

Chaque sous-interface utilise l'encapsulation IEEE 802.1Q afin d'identifier le VLAN correspondant.

### 4. Configuration des liaisons trunk

Les liaisons suivantes ont été configurées en mode trunk :

- R1 ↔ SW1 : GigabitEthernet0/0 sur R1 et GigabitEthernet0/2 sur SW1.
- SW1 ↔ SW2 : GigabitEthernet0/1 sur les deux commutateurs.

Les VLAN autorisés sur ces liaisons sont : 10, 20, 30, 40, 50 et 99.

Cette configuration permet le transport des différents VLAN entre les équipements réseau.

### 5. Configuration du management des commutateurs

Les interfaces virtuelles de management ont été configurées dans le VLAN 99.

| Équipement | Adresse IP | Passerelle |
|---|---|---|
| R1 | 192.168.99.1 | — |
| SW1 | 192.168.99.2 | 192.168.99.1 |
| SW2 | 192.168.99.3 | 192.168.99.1 |

Les tests de connectivité ont confirmé que les trois équipements peuvent communiquer entre eux sur le réseau de management.

### 6. Migration des serveurs

Les deux serveurs ont été déplacés logiquement dans le VLAN 50.

| Serveur | Adresse IP | Passerelle | DNS |
|---|---|---|---|
| SRV1 | 192.168.50.10 | 192.168.50.1 | 192.168.50.10 |
| SRV2 | 192.168.50.20 | 192.168.50.1 | 192.168.50.10 |

Le serveur SRV1 conserve les services DHCP et DNS.

Les enregistrements DNS ont été adaptés aux nouvelles adresses IP :

- `srv1.cra.local` → `192.168.50.10`
- `srv2.cra.local` → `192.168.50.20`

### 7. Configuration du service DHCP

Le serveur DHCP centralisé sur SRV1 a été adapté afin de distribuer automatiquement des adresses IP aux équipements des VLAN utilisateurs.

Quatre pools DHCP ont été configurés :

| Pool | Réseau distribué | Passerelle | DNS |
|---|---|---|---|
| ADMINISTRATION | 192.168.10.0/24 | 192.168.10.1 | 192.168.50.10 |
| DIRECTION | 192.168.20.0/24 | 192.168.20.1 | 192.168.50.10 |
| TECHNIQUE | 192.168.30.0/24 | 192.168.30.1 | 192.168.50.10 |
| VISITEURS | 192.168.40.0/24 | 192.168.40.1 | 192.168.50.10 |

Les plages DHCP commencent à l'adresse `.100` dans chaque réseau, avec une capacité maximale configurée à 50 clients par pool.

### 8. Configuration du relais DHCP

Afin de permettre aux clients des différents VLAN de communiquer avec le serveur DHCP situé dans le VLAN 50, un relais DHCP a été configuré sur R1.

La commande suivante a été ajoutée aux sous-interfaces des VLAN 10, 20, 30 et 40 :

```cisco
ip helper-address 192.168.50.10
```

Cette configuration permet de transmettre les requêtes DHCP des clients vers le serveur centralisé.

### 9. Tests et validations

Les tests suivants ont été effectués :

- Vérification de l'état des six sous-interfaces du routeur.
- Vérification des liaisons trunk entre les équipements.
- Tests de communication entre R1, SW1 et SW2.
- Tests de communication entre les serveurs.
- Vérification de la résolution DNS.
- Attribution automatique d'adresses IP aux clients des VLAN 10, 20, 30 et 40.
- Tests de connectivité entre les postes clients et les serveurs.

Les tests réalisés ont été concluants.

### 10. État d'avancement et prochaines étapes

La segmentation VLAN, le routage inter-VLAN et le DHCP centralisé sont opérationnels.

Les prochaines étapes prévues sont :

- Configuration du point d'accès Wi-Fi et des postes visiteurs.
- Mise en place de règles de sécurité entre les VLAN.
- Restriction des communications du réseau visiteurs vers les réseaux internes.
- Réalisation de tests de sécurité et de connectivité.
- Ajout d'une simulation d'accès Internet dans une phase ultérieure.


---
*Document évolutif : il sera complété à chaque étape du projet.*
