# Commandes utilisées

Ce document regroupe les principales commandes utilisées durant le TP de mise en œuvre du protocole SNMP.

---

# Installation de SNMP

## Ubuntu Server

```bash
sudo apt update
sudo apt install snmp snmpd snmp-mibs-downloader
```

Installation du service SNMP.

---

## Ubuntu Desktop

```bash
sudo apt update
sudo apt install snmp snmp-mibs-downloader
```

Installation des outils SNMP permettant d'interroger les agents.

---

# Gestion du service

Vérifier l'état du service :

```bash
sudo systemctl status snmpd
```

Démarrer le service :

```bash
sudo systemctl start snmpd
```

Redémarrer le service :

```bash
sudo systemctl restart snmpd
```

---

# Vérification de la configuration

```bash
cat /etc/snmp/snmpd.conf
```

---

# Tests SNMP

Informations système :

```bash
snmpwalk -v2c -c public <adresse_IP> system
```

Informations sur les interfaces :

```bash
snmpwalk -v2c -c public <adresse_IP> interfaces
```

Afficher une valeur précise :

```bash
snmpget -v2c -c public <adresse_IP> <OID>
```

Afficher une table :

```bash
snmptable -v2c -c public <adresse_IP> ifTable
```

Table de routage :

```bash
snmpwalk -v2c -c public <adresse_IP> ipForward
```

---

# Cisco IOS

Afficher la configuration SNMP :

```bash
show running-config | include snmp
```

Vérifier les interfaces :

```bash
show ip interface brief
```

Afficher la table de routage :

```bash
show ip route
```