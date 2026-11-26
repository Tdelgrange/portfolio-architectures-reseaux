# Présentation du projet — Circuit Racing Avignon

## 1. Présentation générale

Le projet consiste à concevoir et simuler une infrastructure réseau informatique pour une organisation fictive nommée Circuit Racing Avignon (CRA).

Cette organisation est spécialisée dans l'organisation d'événements automobiles et l'accueil de compétitions sportives.

Elle dispose de plusieurs espaces nécessitant des ressources informatiques et des moyens de communication réseau.

L'objectif est de mettre en place une infrastructure structurée, évolutive et sécurisée permettant de répondre aux besoins des différents services.

## 2. Contexte de l'organisation

Le Circuit Racing Avignon est composé de deux bâtiments principaux.

### Bâtiment A — Administration et direction de course

Ce bâtiment regroupe :
- Le service administratif.
- La direction de course.
- Le poste de gestion du chronométrage.
- Le local informatique principal.

### Bâtiment B — Technique et accueil visiteurs

Ce bâtiment regroupe :
- Les locaux du service technique.
- Les postes informatiques techniques.
- L'espace d'accueil des visiteurs.
- Une zone couverte par un réseau Wi-Fi destiné aux visiteurs.

Les deux bâtiments sont reliés par une liaison réseau Ethernet.

## 3. Objectifs du projet

Les objectifs sont les suivants :

- Concevoir une architecture réseau adaptée aux besoins de l'organisation.
- Mettre en place une segmentation logique à l'aide de VLAN.
- Définir un plan d'adressage IPv4 cohérent.
- Configurer le routage inter-VLAN.
- Mettre en place les services DHCP et DNS.
- Séparer les réseaux internes du réseau visiteurs.
- Définir des règles de filtrage entre les différents réseaux.
- Réaliser des tests de connectivité et de sécurité.
- Documenter les configurations et les résultats obtenus.

## 4. Besoins informatiques

L'organisation dispose des équipements suivants :

| Service | Équipements |
|---|---|
| Administration | 4 postes informatiques et 1 imprimante |
| Direction de course | 4 postes informatiques |
| Technique | 2 postes informatiques |
| Informatique | 1 serveur central |
| Chronométrage | 1 serveur dédié |
| Visiteurs | 4 clients Wi-Fi |

Le serveur central hébergera les services réseau nécessaires au fonctionnement de l'infrastructure.

Le serveur de chronométrage hébergera une application fictive utilisée par la direction de course.

## 5. Contraintes du projet

Le projet devra respecter les contraintes suivantes :

- L'infrastructure doit être entièrement simulée.
- Aucun équipement réel de chronométrage ou de sécurité sportive ne sera connecté.
- Les différents services doivent être séparés logiquement.
- Le réseau visiteurs ne doit pas accéder aux ressources internes.
- Les équipements réseau doivent être administrables.
- L'architecture doit pouvoir évoluer sans nécessiter une refonte complète.

## 6. Environnement technique

La première version de l'infrastructure sera réalisée avec Cisco Packet Tracer.

Les équipements utilisés seront des équipements réseau simulés.

Une version approfondie pourra ensuite être étudiée avec GNS3 et des systèmes Linux virtualisés.

## 7. Périmètre du projet

Le projet comprend :

- La conception physique et logique du réseau.
- Le plan d'adressage IPv4.
- La création des VLAN.
- La configuration des équipements réseau.
- La mise en place des services réseau.
- Le filtrage des communications.
- Les tests et la validation.
- La documentation technique.

Les équipements et applications spécifiques au fonctionnement sportif du circuit seront représentés uniquement à des fins pédagogiques.

## 8. État d'avancement

**Phase actuelle :** Analyse du besoin et définition du contexte.

Les configurations réseau et les tests seront documentés au fur et à mesure de leur réalisation.