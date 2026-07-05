# Difficultés rencontrées

## Problème 1

L'agent SNMP ne répondait pas.

### Cause

Le service n'était pas démarré.

### Solution

Vérification du service avec :

```bash
systemctl status snmpd
```

Puis redémarrage du service.

---

## Problème 2

Impossible d'interroger certains objets de la MIB.

### Cause

OID incorrect.

### Solution

Consultation de la documentation de la MIB et utilisation du bon OID.

---

## Problème 3

Aucune réponse du routeur Cisco.

### Cause

Configuration SNMP incomplète.

### Solution

Vérification de la communauté SNMP et de la connectivité réseau.