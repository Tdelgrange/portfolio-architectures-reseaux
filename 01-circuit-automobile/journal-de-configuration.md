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

---

*Document évolutif : il sera complété à chaque étape du projet.*
