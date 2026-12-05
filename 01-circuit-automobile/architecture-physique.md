# Architecture physique — Circuit Racing Avignon

## 1. Présentation

L'architecture physique du projet Circuit Racing Avignon repose sur deux bâtiments reliés par une liaison Ethernet entre deux commutateurs administrables.

L'objectif est de fournir une infrastructure réseau centralisée, évolutive et adaptée aux besoins des différents services.

## 2. Répartition des équipements

### Bâtiment A — Administration et direction de course

Ce bâtiment accueille :
- Un routeur principal R1
- Un commutateur principal SW1
- Quatre postes administratifs
- Quatre postes de direction de course
- Un serveur DHCP/DNS
- Un serveur de chronométrage
- Une imprimante réseau

### Bâtiment B — Technique et accueil visiteurs

Ce bâtiment accueille :
- Un commutateur secondaire SW2
- Deux postes techniques
- Un point d'accès Wi-Fi AP1
- Quatre ordinateurs portables visiteurs

## 3. Rôle des équipements réseau

| Équipement | Fonction |
|---|---|
| R1 | Assurer le routage entre les différents réseaux |
| SW1 | Centraliser les connexions du bâtiment A |
| SW2 | Connecter les équipements du bâtiment B |
| AP1 | Fournir une connectivité Wi-Fi aux visiteurs |
| SRV1 | Héberger les services DHCP et DNS |
| SRV2 | Héberger le service de chronométrage |

## 4. Interconnexion

Le routeur R1 est relié au commutateur principal SW1.

Les commutateurs SW1 et SW2 sont reliés par une liaison Ethernet inter-bâtiments.

Les équipements terminaux sont connectés au commutateur de leur bâtiment.

Le point d'accès AP1 est raccordé à SW2 par Ethernet. Les ordinateurs portables visiteurs communiquent avec celui-ci par Wi-Fi.

## 5. Choix techniques

Pour cette première simulation, l'infrastructure est conçue avec des équipements Cisco disponibles dans Packet Tracer.

La liaison inter-bâtiments sera simulée en Ethernet. Dans une installation réelle, une liaison fibre optique pourrait être privilégiée selon la distance et les contraintes du site.

L'accès Internet n'est pas intégré à cette première étape. Il sera ajouté dans une phase ultérieure du projet.

## 6. Évolution prévue

L'architecture pourra ensuite évoluer avec :
- La segmentation du réseau en VLAN
- Le routage inter-VLAN
- La mise en place de règles de sécurité
- La simulation d'un accès Internet
- Des tests de connectivité et de fonctionnement