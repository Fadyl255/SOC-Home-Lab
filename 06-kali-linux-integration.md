# Partie 6 — Intégration de Kali Linux

Kali Linux joue deux rôles dans ce laboratoire : machine de test, et source de journaux Linux (notamment les échecs d'authentification SSH).

## Problème rencontré : disque de la VM

En important la VM Kali dans VMware, j'ai obtenu une erreur de taille de disque (`Capacity mismatch for disk ... kali-disk1.vmdk`) :

![Erreur VMware : capacity mismatch sur le disque Kali](images/29-kali-vmdk-capacity-mismatch-error.png)

Après correction de la VM, j'ai aussi dû la **replacer sur le réseau VMnet8** (`192.168.99.0/24`) pour qu'elle puisse joindre le serveur Splunk.

## VMware Tools

J'ai vérifié que les outils d'intégration VMware (`open-vm-tools`) étaient installés et actifs :

```bash
systemctl status open-vm-tools --no-pager
dpkg -l | grep open-vm-tools
```

![Service open-vm-tools actif](images/30-kali-open-vm-tools-status.png)

![Paquets open-vm-tools installés](images/31-kali-open-vm-tools-packages.png)

![Vérification des VMware Tools après redémarrage](images/32-kali-vmware-tools-verified.png)

## Envoi des journaux vers Splunk

Kali utilise le Universal Forwarder Linux, configuré pour envoyer vers `192.168.99.20:9997`. Les journaux système (`/var/log/syslog`) arrivent bien dans Splunk avec l'hôte `kali` :

![Journaux syslog de Kali dans Splunk](images/33-kali-syslog-in-splunk.png)

Recherche utilisée pour les échecs SSH :

```spl
index=main host=kali ("Failed password" OR "Failed publickey" OR "authentication failure")
| stats count by host, source
```

## Résultat

Splunk reçoit maintenant les journaux des trois machines : DC01, Windows 10 et Kali. Mais Windows n'enregistre pas tous les événements utiles par défaut : il faut activer l'audit (partie 7).
