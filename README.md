![ATLANTIS, réseau industriel ICAM et BETETA](assets/atlantis-banner.svg)

# 🏭 ATLANTIS | Réseau industriel dans Packet Tracer

**ICAM Strasbourg · SNI 5 · EC09-SNI-UrbaSI**  
Support pédagogique de Stéphane Beteta · [formation.beteta.org](https://formation.beteta.org)

L’atelier ATLANTIS possède trois lignes d’embouteillage. Ce TP consiste à configurer son réseau OT/IT, vérifier les chemins autorisés et bloqués, puis mesurer les effets d’une coupure de la liaison IT.

Le dépôt rassemble le sujet PDF, la maquette de départ câblée et les configurations de référence. Les étapes détaillées et les annexes IOS figurent dans le PDF.

## 📂 Accéder aux documents

| Ressource | Contenu | Utilisation |
| --- | --- | --- |
| 📘 [Sujet du TP](docs/Projet_ATLANTIS_.pdf) | Document de 12 pages, étapes guidées et annexes IOS | À lire avant de configurer |
| 🧩 [Maquette de départ](packet-tracer/ATLANTIS_Depart.pkt) | Infrastructure Packet Tracer fournie | À ouvrir dans Packet Tracer 9.0.1 |
| ⚙️ [Configurations de référence](configurations/) | 13 fichiers texte, dont 4 blocs IOS | Commandes réseau et réglages des terminaux |
| 📦 [Archive originale des configurations](archives/Configurations.zip) | Archive fournie, conservée à l’identique | Téléchargement de l’ensemble des fiches |

Les trois fichiers d’origine sont conservés sans modification. Le dossier `configurations/` reprend les fichiers de l’archive pour permettre leur lecture directement dans GitHub.

## 🎯 Objectifs du TP

- Affecter les ports de l’atelier aux VLAN 10, 20, 30 et 40.
- Établir le trunk 802.1Q et le routage par sous-interfaces sur le Cisco 2911.
- Adresser les hôtes, les interfaces du routeur et la gestion des switches IT/DMZ.
- Bloquer l’accès à l’Historian depuis l’IT et la DMZ avec les ACL 101 et 102.
- Repérer les échanges fonctionnels F01 à F07 et distinguer les mesures IP des échanges applicatifs.
- Effectuer les essais T1 à T9 et vérifier la continuité des communications pendant une coupure IT.

## 🚀 Démarrer

### 📥 Télécharger Cisco Packet Tracer 9.0.1

Choisissez le lien correspondant à votre système d’exploitation. Les fichiers sont hébergés sur MEGA.

| Système d’exploitation | Téléchargement |
| --- | --- |
| 🪟 Microsoft Windows | [Télécharger Packet Tracer 9.0.1](https://mega.nz/file/j8Z1ATDY#P2eUyjFYI8vRIixS1zD6mknYrlIQkQYRQdnFFOGU0KQ) |
| 🍎 macOS | [Télécharger Packet Tracer 9.0.1](https://mega.nz/file/uhRVHK7I#EAOiv_Y4VgQovcNjLj2fq9fDujCmpo2oU9y7BGb5hmY) |
| 🐧 GNU/Linux | [Télécharger Packet Tracer 9.0.1](https://mega.nz/file/6s512QpC#CnwkGGuHYtCCM4f3_Hq9JNV1TOdETEfjuJjPPGgvK6w) |

### 🛠️ Préparer la maquette

1. Téléchargez le dépôt avec **Code > Download ZIP**, puis décompressez-le.
2. Utilisez **Cisco Packet Tracer 9.0.1**, version indiquée par le sujet.
3. Ouvrez `packet-tracer/ATLANTIS_Depart.pkt` et enregistrez une copie sous `ATLANTIS_GROUPE_X.pkt`.
4. Suivez les étapes du [PDF](docs/Projet_ATLANTIS_.pdf) : infrastructure, VLAN, routage, hôtes, cartographie, recette et continuité.
5. Utilisez les fichiers `.ios.txt` dans le CLI de l’équipement correspondant. Les autres fichiers `.txt` décrivent des réglages à effectuer dans l’interface graphique de Packet Tracer.
6. Relevez vos résultats et conservez les preuves demandées avant de remettre votre maquette.

Le sujet décrit une maquette de départ sans adressage ni VLAN du TP, avec **13 appareils**, **11 câbles Ethernet** et un dispositif d’alimentation supplémentaire. Contrôlez cet état à l’ouverture comme indiqué en page 2.

## 🗺️ Architecture réseau

```mermaid
flowchart TD
    R["R-ATLANTIS · Cisco 2911"]
    OT["SW-ATELIER · trunk 802.1Q"]
    DMZ["SW-DMZ · 172.20.50.0/24"]
    IT["SW-IT · 10.10.0.0/16"]
    V10["VLAN 10 · L1 · S7-1500"]
    V20["VLAN 20 · L2 · M340 et HMI"]
    V30["VLAN 30 · L3 · Passerelle"]
    V40["VLAN 40 · SCADA et Historian"]
    APP["MESX et ERP"]
    R --- OT
    R --- DMZ
    R --- IT
    OT --- V10
    OT --- V20
    OT --- V30
    OT --- V40
    IT --- APP
```

Ce schéma résume les rattachements réseau. La topologie physique et les ports à contrôler figurent dans le sujet. Le Modicon L3 représente le côté série RS-485/Modbus RTU : son port Ethernet reste désactivé et la liaison série est représentée par une note.

### Plan des zones

| Zone | Réseau | Interface de passerelle | Adresse de passerelle |
| --- | --- | --- | --- |
| OT_L1 / VLAN 10 | `192.168.10.0/24` | `Gi0/0.10` | `192.168.10.1` |
| OT_L2 / VLAN 20 | `192.168.20.0/24` | `Gi0/0.20` | `192.168.20.1` |
| OT_L3 / VLAN 30 | `192.168.30.0/24` | `Gi0/0.30` | `192.168.30.1` |
| OT_SCADA / VLAN 40 | `192.168.40.0/24` | `Gi0/0.40` | `192.168.40.1` |
| DMZ industrielle | `172.20.50.0/24` | `Gi0/1` | `172.20.50.1` |
| IT | `10.10.0.0/16` | `Gi0/2` | `10.10.0.1` |

### Adressage des terminaux

| Équipement | IPv4 | Passerelle | Fiche |
| --- | --- | --- | --- |
| Siemens S7-1500 | `192.168.10.10/24` | `192.168.10.1` | [Ligne 1](configurations/Siemens_S7-1500.txt) |
| Schneider M340 | `192.168.20.10/24` | `192.168.20.1` | [Ligne 2](configurations/Schneider_M340.txt) |
| HMI-L2 | `192.168.20.20/24` | `192.168.20.1` | [Pupitre](configurations/HMI-L2.txt) |
| Passerelle L3 | `192.168.30.10/24` | `192.168.30.1` | [Passerelle](configurations/Passerelle_L3.txt) |
| SCADAProd | `192.168.40.10/24` | `192.168.40.1` | [Supervision](configurations/SCADAProd.txt) |
| Historian | `192.168.40.20/24` | `192.168.40.1` | [Historisation](configurations/Historian.txt) |
| MESX | `10.10.1.10/16` | `10.10.0.1` | [MES](configurations/MESX.txt) |
| ERP | `10.10.2.10/16` | `10.10.0.1` | [Gestion](configurations/ERP.txt) |

SW-IT possède l’adresse de gestion `10.10.0.2/16` ; SW-DMZ utilise `172.20.50.2/24`. Modicon L3 ne reçoit aucune adresse Ethernet dans cette maquette.

## ⚙️ Configurations réseau

| Équipement | Fichier | Fonction |
| --- | --- | --- |
| R-ATLANTIS | [R-ATLANTIS.ios.txt](configurations/R-ATLANTIS.ios.txt) | Sous-interfaces OT, routage et ACL |
| SW-ATELIER | [SW-ATELIER.ios.txt](configurations/SW-ATELIER.ios.txt) | VLAN, ports d’accès et trunk |
| SW-IT | [SW-IT.ios.txt](configurations/SW-IT.ios.txt) | Gestion du switch IT |
| SW-DMZ | [SW-DMZ.ios.txt](configurations/SW-DMZ.ios.txt) | Gestion du switch DMZ |

Les blocs IOS commencent par `enable` et se terminent par `write memory`. Vérifiez le nom de l’équipement et le mode du CLI avant de coller les commandes.

## 🔁 Cartographie fonctionnelle F01 à F07

| Repère | Échange du scénario | Point à documenter |
| --- | --- | --- |
| F01 | L1 / SCADAProd | Siemens S7-1500 ; Profinet et IO-Link sur le terrain ; pilote SCADA à préciser |
| F02 | L2 / SCADAProd | Schneider M340 ; Modbus TCP sur la ligne ; pilote SCADA à confirmer |
| F03 | L3 / passerelle / SCADAProd | Modicon série, RS-485/Modbus RTU puis Ethernet/Modbus TCP |
| F04 | SCADAProd / Historian | Historisation dans la zone OT |
| F05 | SCADAProd vers MESX | CSV de fin de poste ; accès direct IT à l’Historian bloqué |
| F06 | MESX vers les opérateurs | Ressaisie manuelle des ordres dans les pupitres ou le SCADA |
| F07 | MESX / ERP | API REST ou fichiers traités la nuit selon le scénario |

Ces relations décrivent le scénario métier. Les essais de ce TP vérifient IPv4 et ICMP ; ils ne valident pas les protocoles industriels ni les transferts de fichiers.

## 🧪 Recette T1 à T9

**Les valeurs ci-dessous sont les résultats attendus du sujet. Les résultats observés sont à relever pendant le TP.**

| Essai | Source | Commande | Résultat attendu |
| --- | --- | --- | --- |
| T1 | SCADAProd | `ping 192.168.40.20` | Réponse de l’Historian |
| T2 | SCADAProd | `ping 192.168.10.10` | Réponse du PLC L1 |
| T3 | SCADAProd | `ping 192.168.20.10` | Réponse du M340 |
| T4 | SCADAProd | `ping 192.168.30.10` | Réponse de la passerelle L3 |
| T5 | MESX | `ping 10.10.2.10` | Réponse de l’ERP |
| T6 | MESX | `ping 192.168.40.10` | Réponse du SCADA |
| T7 | MESX | `ping 192.168.40.20` | Échec attendu, ACL 101 |
| T8 | SW-DMZ | `ping 192.168.40.10` | Réponse du SCADA |
| T9 | SW-DMZ | `ping 192.168.40.20` | Échec attendu, ACL 102 |

Comparez `show access-lists` avant et après T7 et T9. Un premier ping peut échouer pendant la résolution ARP ou la convergence des ports ; recommencez après quelques secondes.

### 🔌 Essai de continuité

La panne du scénario est représentée par un `shutdown` temporaire de **Gi0/2 sur R-ATLANTIS**. Il n’est pas nécessaire d’attendre les 20 minutes annoncées dans le scénario.

| Communication | Pendant la coupure IT | Explication |
| --- | --- | --- |
| SCADAProd → Passerelle L3 | Réussite attendue | Le chemin reste dans l’OT |
| MESX → ERP | Réussite attendue | Même switch et même réseau IT `/16` |
| MESX → SCADAProd | Échec attendu | Gi0/2 coupe le chemin entre IT et OT |

Ne sauvegardez pas la panne temporaire. Réactivez Gi0/2 avec `no shutdown`, rejouez T6 et T7, puis enregistrez la configuration et la maquette. Fermez et rouvrez le fichier pour contrôler la persistance avec T4 et T6.

## 📋 Travail à remettre

- La maquette `ATLANTIS_GROUPE_X.pkt`, avec Gi0/2 réactivée et les configurations IOS enregistrées.
- Le relevé des neuf essais T1 à T9 et des trois mesures pendant la coupure.
- Deux preuves lisibles : `show interfaces trunk` sur SW-ATELIER et l’ACL 101 associée à T7.
- Deux phrases expliquant pourquoi T5 continue de fonctionner pendant la coupure alors que T6 échoue.

## 🔎 Périmètre de la simulation

Le sujet utilise des équipements génériques Packet Tracer pour représenter les automates et les services industriels. Le côté série de L3 est schématisé, les services applicatifs des serveurs restent désactivés et OPC UA relève d’une évolution cible.

Les ACL interdisent l’accès à `192.168.40.20` depuis les interfaces IT et DMZ, puis autorisent les autres destinations. Ce filtrage partiel sert aux essais du TP. Il ne constitue pas une politique complète de sécurité industrielle. Les essais de continuité mesurent la joignabilité IP ; le stockage local et la reprise des CSV demanderaient des essais applicatifs supplémentaires.

La documentation du dépôt est établie à partir des fichiers fournis. La maquette `.pkt` doit être ouverte et les essais exécutés dans Packet Tracer pour confirmer son fonctionnement.

## 👤 Référence pédagogique

**Stéphane Beteta** · ICAM Strasbourg · SNI 5 · EC09-SNI-UrbaSI  
🌐 [www.beteta.org](https://www.beteta.org) · 📚 [formation.beteta.org](https://formation.beteta.org)

Les documents conservent leurs mentions d’origine. Aucune licence de réutilisation supplémentaire n’est ajoutée par ce dépôt.
