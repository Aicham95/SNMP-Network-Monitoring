# TP : Mise en œuvre et supervision d'un réseau avec SNMP

## Présentation

Ce projet présente la mise en œuvre du protocole **SNMP (Simple Network Management Protocol)** dans un environnement simulé sous **GNS3**.

L'objectif est de mettre en place un système de supervision permettant de surveiller des équipements réseau Linux et Cisco, d'interroger leurs informations de gestion et d'observer les modifications de l'état du réseau grâce aux outils SNMP.

Ce travail a été réalisé dans le cadre de ma formation en **Master 2 Réseaux, Sécurité et Systèmes Distribués (RSSD)**.

---

## Objectifs du TP

Les principaux objectifs étaient :

- Étudier la structure de la MIB-II.
- Installer et configurer un agent SNMP sous Ubuntu Server.
- Configurer un agent SNMP sur un routeur Cisco.
- Utiliser les outils SNMP pour interroger les équipements.
- Consulter les tables de routage via SNMP.
- Surveiller les interfaces réseau.
- Observer les changements après la désactivation d'interfaces réseau.

---

## Environnement utilisé

- GNS3
- Ubuntu Server
- Ubuntu Desktop
- Routeurs Cisco IOS
- Net-SNMP
- SNMP v2c / v1
- Linux

---

## 📂 Contenu du dépôt

| Élément | Description |
|---------|-------------|
| 📄 **README.md** | Présentation du projet et objectifs du TP. |
| 📑 **Rapport-SNMP-Etudes de la MIB-2.pdf** | Rapport complet du laboratoire. |
| ⚙️ **configurations/** | Fichiers de configuration Ubuntu Server et Cisco Router. |
| 📚 **documentation/** | Commandes utilisées, résultats obtenus et difficultés rencontrées. |
| 🖼️ **images/** | Topologie du réseau et captures d'écran des différentes étapes du TP. |

---

## Architecture du laboratoire

La topologie du réseau utilisée est disponible dans le dossier **images/**.

---

## Contenu du dépôt

Le dépôt contient :

- le rapport complet du TP ;
- les principales configurations réalisées ;
- les commandes SNMP utilisées ;
- des captures d'écran illustrant les résultats obtenus.

---

## Compétences développées

Au cours de ce projet, j'ai développé les compétences suivantes :

- Configuration d'un agent SNMP sous Linux ;
- Configuration SNMP sur des routeurs Cisco ;
- Utilisation des commandes `snmpwalk`, `snmpget` et `snmptable` ;
- Consultation des objets de la MIB-II ;
- Lecture des tables de routage ;
- Supervision des interfaces réseau ;
- Diagnostic et résolution de problèmes liés à SNMP.

---

## Résultats obtenus

Les différents tests ont permis de :

- vérifier le bon fonctionnement des agents SNMP ;
- récupérer les informations système des équipements ;
- afficher les tables de routage ;
- surveiller les interfaces réseau ;
- constater les modifications de la topologie après la désactivation d'interfaces.

---

## Auteur

**Aichatou Diallo SY**

Étudiante en Master 2 Réseaux, Sécurité et Systèmes Distribués (RSSD)