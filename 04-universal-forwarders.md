# Partie 4 — Réception Splunk et Universal Forwarders

Deux éléments sont nécessaires pour que les journaux arrivent dans Splunk :

- **côté serveur**, Splunk doit écouter sur un port de réception ;
- **côté machines**, un agent léger — le **Splunk Universal Forwarder** — envoie les journaux vers ce port.

## Ouvrir le port de réception 9997

Dans Splunk : **Settings → Forwarding and receiving** :

![Page Forwarding and receiving](images/21-forwarding-and-receiving-page.png)

Dans **Configure receiving**, j'ai ajouté le port `9997`, le port standard pour les forwarders :

![Configuration du port d'écoute 9997](images/22-configure-receiving-port-9997.png)

![Enregistrement du port 9997](images/23-save-receiving-port-9997.png)

## Installer le Universal Forwarder sur Windows

J'ai téléchargé le Universal Forwarder 10.6.2.5 pour Windows :

![Téléchargement du Universal Forwarder pour Windows](images/24-universal-forwarder-download.png)

Pendant l'installation, l'étape **Deployment Server** est optionnelle et je l'ai laissée vide. Ce qui compte, c'est l'étape suivante, le **Receiving Indexer**, où j'ai indiqué le serveur Splunk : `192.168.99.20:9997`.

![Étape Deployment Server (laissée vide)](images/25-forwarder-deployment-server-step.png)

![Installation du Universal Forwarder terminée](images/26-forwarder-installation-complete.png)

Le forwarder a été installé sur **DC01** et sur **Windows 10**. Pour vérifier la destination configurée :

```powershell
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" list forward-server
```

## Résultat

Le serveur écoute sur `9997` et les forwarders savent où envoyer leurs données. Il reste à leur dire **quels** journaux envoyer : c'est la partie 5.
