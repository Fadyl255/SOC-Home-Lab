# Partie 3 — Installation de Splunk Enterprise sur Ubuntu

Splunk Enterprise est le cœur du laboratoire : c'est lui qui reçoit, indexe et permet de rechercher tous les journaux.

## Adresse IP fixe sur Ubuntu

Comme DC01, le serveur Splunk a besoin d'une adresse fixe, puisque tous les forwarders vont l'utiliser comme destination. Configuration appliquée :

```text
Adresse    : 192.168.99.20/24
Passerelle : 192.168.99.2
DNS        : 192.168.99.10
```

Vérification : l'interface `ens33` a bien `192.168.99.20`, DC01 répond au ping, et Internet est joignable (`8.8.8.8`) :

![IP statique 192.168.99.20 et tests ping vers DC01 et Internet](images/12-ubuntu-static-ip-and-ping-tests.png)

## Téléchargement de Splunk

Sur le site de Splunk, la page de téléchargement propose plusieurs systèmes :

![Page de téléchargement de Splunk Enterprise 10.6.2.5](images/13-splunk-download-page.png)

J'ai choisi l'onglet **Linux** et le paquet `.deb`, adapté à Ubuntu :

![Paquet .deb pour Linux](images/14-splunk-download-linux-deb.png)

Après acceptation du contrat de licence :

![Acceptation du contrat de licence](images/15-splunk-license-agreement.png)

le téléchargement démarre (environ 1,5 Go) :

![Téléchargement du fichier splunk-10.6.2.5-linux-amd64.deb](images/16-splunk-deb-download.png)

## Transfert vers Ubuntu

Le fichier a été téléchargé sur la machine hôte Windows. Je l'ai copié vers le serveur Ubuntu avec `scp` :

```powershell
scp "C:\Users\<utilisateur>\Downloads\splunk-10.6.2.5-...-linux-amd64.deb" ubuntu@192.168.99.20:/home/ubuntu/
```

![Transfert du paquet .deb vers Ubuntu avec scp](images/17-scp-deb-to-ubuntu.png)

## Installation

Sur Ubuntu, installation du paquet avec `dpkg` :

```bash
sudo dpkg -i /home/ubuntu/splunk-10.6.2.5-*-linux-amd64.deb
```

![Installation de Splunk avec dpkg](images/18-dpkg-install-splunk.png)

L'installation se termine par `complete` dans `/opt/splunk` :

![Installation terminée](images/19-dpkg-install-complete.png)

## Premier démarrage

```bash
sudo chown -R ubuntu:ubuntu /opt/splunk
/opt/splunk/bin/splunk start --accept-license
sudo /opt/splunk/bin/splunk enable boot-start -user ubuntu
```

La dernière commande active le démarrage automatique de Splunk à chaque redémarrage du serveur.

L'interface web est alors accessible sur `http://192.168.99.20:8000` :

![Page d'accueil de Splunk Enterprise](images/20-splunk-web-home.png)

## Résultat

Splunk fonctionne et démarre automatiquement, mais il ne reçoit encore aucune donnée. Il faut maintenant ouvrir un port de réception et installer les forwarders : c'est la partie 4.
