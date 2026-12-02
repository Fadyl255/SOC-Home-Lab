# Partie 5 — Vérification de l'ingestion des données

Un forwarder installé n'envoie rien tant qu'on ne lui a pas dit quoi collecter. Cela se fait dans le fichier `inputs.conf`.

## Configurer inputs.conf

Sur chaque machine Windows, j'ai créé le fichier :

```text
C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf
```

avec les trois journaux Windows principaux :

```ini
[WinEventLog://Application]
index = main
disabled = false

[WinEventLog://Security]
index = main
disabled = false

[WinEventLog://System]
index = main
disabled = false
```

Puis redémarrage du service pour prendre en compte la configuration :

```powershell
Restart-Service SplunkForwarder
```

## Vérifier dans Splunk

La recherche suivante compte les événements par machine et par type de source :

```spl
index=main
| stats count by host, sourcetype
```

Les premiers événements de DC01 arrivent — Application, Security et System :

![Événements de DC01 par sourcetype](images/27-dc01-events-by-sourcetype.png)

Puis, une fois le forwarder du poste configuré, Windows 10 (`DESKTOP-QA4NGFE`) apparaît aussi :

![Événements de DC01 et de Windows 10 dans Splunk](images/28-dc01-and-windows10-events.png)

## Résultat

Les deux machines Windows envoient leurs journaux dans Splunk. Prochaine étape : ajouter Kali Linux comme source.
