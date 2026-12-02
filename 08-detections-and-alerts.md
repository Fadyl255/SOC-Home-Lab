# Partie 8 — Détections SPL et alertes

Avec les bons journaux dans Splunk, j'ai écrit une recherche SPL par comportement à surveiller, puis transformé certaines en alertes. Toutes les recherches sont aussi dans [`spl/searches.spl`](spl/searches.spl).

## Recherches SPL

### Échecs de connexion Windows

```spl
index=main sourcetype=WinEventLog:Security EventCode=4625
| stats count by host, Account_Name, Source_Network_Address
```

### Comptes verrouillés

```spl
index=main sourcetype=WinEventLog:Security EventCode=4740
| stats count by host, Account_Name, Caller_Computer_Name
```

### Changements de groupes AD

```spl
index=main sourcetype=WinEventLog:Security
(EventCode=4728 OR EventCode=4729 OR EventCode=4732 OR EventCode=4733)
| stats count by host, EventCode, Account_Name, Group_Name
```

### Connexions privilégiées

```spl
index=main sourcetype=WinEventLog:Security EventCode=4672
| stats count by host, Account_Name, Logon_ID
```

### Échecs SSH Kali

```spl
index=main host=kali ("Failed password" OR "Failed publickey" OR "authentication failure")
| stats count by host, source
```

### Événements par hôte

```spl
index=main
| stats count by host
| sort - count
```

## Alertes

### Brute Force — Windows Logon Failure

Basée sur la recherche `4625`, déclenchée dès qu'il y a au moins un résultat :

![Alerte Brute Force - Windows Logon Failure](images/38-alert-brute-force-windows-logon-failure.png)

### kali - failed ssh log

Alerte sur les échecs SSH de Kali, déclenchée **par résultat**, avec l'action **Add to Triggered Alerts** et une sévérité **High** :

![Création de l'alerte kali - failed ssh log](images/39-alert-kali-failed-ssh.png)

L'alerte est enregistrée et activée :

![Alerte kali - failed ssh log activée](images/40-alert-kali-failed-ssh-enabled.png)

### Liste des alertes

- `Brute Force - Windows Logon Failure`
- `Active Directory Group Change`
- `Privileged Logon Detected`
- `kali - failed ssh log`

Les alertes ajoutent actuellement les résultats aux **Triggered Alerts** de Splunk. Les notifications e-mail ou webhook ne sont pas encore configurées.

## Résultat

Les détections sont en place. Il faut maintenant prouver qu'elles fonctionnent, en déclenchant volontairement les événements : partie 9.
