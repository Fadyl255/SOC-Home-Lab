# Guide de reproduction

## 1. Préparer le réseau VMware

Configurer le laboratoire sur VMnet8 en NAT :

- réseau : `192.168.99.0/24`
- passerelle : `192.168.99.2`
- DHCP : `192.168.99.128` à `192.168.99.254`

Réserver les adresses statiques hors DHCP :

- DC01 : `192.168.99.10`
- Ubuntu/Splunk : `192.168.99.20`

## 2. Configurer DC01

Configurer la carte réseau avec :

```text
Adresse : 192.168.99.10
Masque : 255.255.255.0
Passerelle : 192.168.99.2
DNS temporaire : 192.168.99.2
```

Installer le rôle **Active Directory Domain Services**, puis promouvoir le serveur avec :

```text
Forêt : soc.lab
Nom NetBIOS : SOC
```

Après redémarrage, utiliser le DNS local `127.0.0.1` et vérifier :

```powershell
Get-ADDomain
nslookup dc01.soc.lab
```

## 3. Préparer Windows 10

Conserver DHCP pour l’adresse IP, mais configurer le DNS vers :

```text
192.168.99.10
```

Vérifier le contrôleur de domaine :

```cmd
nltest /dsgetdc:soc.lab
```

Joindre ensuite le domaine `soc.lab` et vérifier avec :

```cmd
whoami
```

## 4. Installer Splunk Enterprise sur Ubuntu

Configurer Ubuntu avec :

```text
Adresse : 192.168.99.20/24
Passerelle : 192.168.99.2
DNS : 192.168.99.10
```

Installer le paquet officiel Splunk Enterprise `.deb`, puis démarrer :

```bash
sudo chown -R ubuntu:ubuntu /opt/splunk
/opt/splunk/bin/splunk start --accept-license
```

Activer le démarrage automatique :

```bash
sudo /opt/splunk/bin/splunk enable boot-start -user ubuntu
```

Créer le port de réception `9997` dans Splunk Web.

## 5. Installer les Universal Forwarders

Installer le Forwarder Windows sur DC01 et Windows 10. Configurer la destination :

```text
192.168.99.20:9997
```

Vérifier :

```powershell
& "C:\Program Files\SplunkUniversalForwarder\bin\splunk.exe" list forward-server
```

Configurer `inputs.conf` avec les journaux Application, Security et System, puis redémarrer le service :

```powershell
Restart-Service SplunkForwarder
```

Sur Kali, utiliser le Universal Forwarder Linux déjà installé et vérifier que les journaux SSH arrivent dans Splunk.

## 6. Activer l’audit

Sur Windows, activer l’audit des connexions :

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

Sur DC01, activer la gestion des comptes et des groupes de sécurité via les GPO dédiées.

## 7. Valider la collecte

```spl
index=main
| stats count by host, sourcetype
```

