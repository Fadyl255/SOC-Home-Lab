# Partie 11 — Exploitation et dépannage

## Contrôles quotidiens

1. Vérifier que Splunk Web est accessible (`http://192.168.99.20:8000`).
2. Vérifier que le port `9997` reçoit des données.
3. Vérifier la présence de DC01 et Windows 10 dans les événements.
4. Vérifier les alertes déclenchées.
5. Vérifier l'heure des machines pour éviter des événements mal classés.

```spl
index=main | stats count by host
```

## Procédure : compte verrouillé

1. Identifier le compte et `Caller_Computer_Name` (événement `4740`).
2. Vérifier les événements `4625` qui précèdent.
3. Déterminer si l'activité est légitime.
4. Déverrouiller le compte uniquement après validation.
5. Documenter l'heure, le compte, la machine source et la décision.

## Procédure : modification de groupe

1. Identifier l'utilisateur ayant effectué la modification.
2. Identifier le groupe modifié.
3. Vérifier si le changement était autorisé.
4. Annuler le changement si nécessaire.
5. Conserver l'événement Splunk comme preuve.

## Dépannage

### Un forwarder Windows est inactif

```powershell
Get-Service SplunkForwarder
Restart-Service SplunkForwarder
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" list forward-server
```

### Aucun événement Windows n'apparaît

- le service `SplunkForwarder` est `Running` ;
- `inputs.conf` est bien dans `etc\system\local` ;
- le port `9997` est configuré dans Splunk ;
- la période de recherche est correcte.

### Aucun événement Kali n'apparaît

- Kali est bien dans `192.168.99.0/24` (voir [partie 6](06-kali-linux-integration.md)) ;
- Kali peut joindre `192.168.99.20` ;
- le forwarder Kali est actif ;
- le filtre de recherche correspond au vrai nom d'hôte et au vrai `sourcetype`.

### Le tableau de bord affiche une erreur de recherches simultanées

Exécuter d'abord les recherches individuellement, réduire le nombre de panneaux lancés en même temps, ou actualiser le tableau de bord une fois les recherches terminées.

### Les résultats sont vides

Un résultat vide n'est pas forcément une erreur : certains événements n'existent que lorsqu'une action est réellement effectuée. Élargir la période à `All time` et reproduire l'événement localement avant de conclure.
