# Exploitation quotidienne du SOC

## Contrôles quotidiens

1. Vérifier que Splunk Web est accessible.
2. Vérifier que le port `9997` reçoit des données.
3. Vérifier la présence de DC01 et Windows 10 dans les événements.
4. Vérifier les alertes déclenchées.
5. Vérifier l’heure des machines pour éviter des événements mal classés.

## Recherches rapides

```spl
index=main | stats count by host
```

```spl
index=main sourcetype=WinEventLog:Security EventCode=4625
```

```spl
index=main sourcetype=WinEventLog:Security EventCode=4740
```

```spl
index=main host=kali ("Failed password" OR "authentication failure")
```

## Procédure face à un compte verrouillé

1. Identifier le compte et `Caller_Computer_Name`.
2. Vérifier les événements `4625` précédents.
3. Vérifier si l’activité est légitime.
4. Déverrouiller le compte uniquement après validation.
5. Documenter l’heure, le compte, la machine source et la décision.

## Procédure face à une modification de groupe

1. Identifier l’utilisateur ayant effectué la modification.
2. Identifier le groupe modifié.
3. Vérifier si le changement était autorisé.
4. Annuler le changement si nécessaire.
5. Conserver l’événement Splunk comme preuve.
