# Dépannage

## Un Forwarder est inactif

Windows :

```powershell
Get-Service SplunkForwarder
Restart-Service SplunkForwarder
```

Vérifier aussi la destination :

```powershell
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" list forward-server
```

## Aucun événement Windows n’apparaît

Vérifier :

- le service `SplunkForwarder` est `Running` ;
- le fichier `inputs.conf` est dans `etc\system\local` ;
- le port `9997` est configuré dans Splunk ;
- la période temporelle de la recherche est correcte.

## Aucun événement Kali n’apparaît

Vérifier :

- l’adresse IP Kali est dans `192.168.99.0/24` ;
- Kali peut joindre `192.168.99.20` ;
- le Forwarder Kali est actif ;
- le filtre de recherche correspond au véritable nom d’hôte et au véritable `sourcetype`.

## Le tableau de bord affiche une erreur de concurrence

Exécuter d’abord les recherches individuellement. Réduire le nombre de panneaux lancés simultanément ou actualiser le tableau de bord après la fin des recherches.

## Les résultats sont vides

Un résultat vide ne signifie pas forcément une erreur : certains événements n’existent que lorsqu’une action est réellement effectuée. Vérifier la période avec `All time` et tester l’événement localement avant de conclure.
