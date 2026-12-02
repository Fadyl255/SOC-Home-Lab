# Partie 1 — Configuration du réseau VMware

Avant d'installer quoi que ce soit, toutes les machines doivent se trouver sur le même réseau et certaines d'entre elles (le contrôleur de domaine et le serveur Splunk) ont besoin d'une adresse fixe. Tout le laboratoire tourne sur le réseau NAT **VMnet8** de VMware Workstation.

## Le réseau VMnet8

J'ai ouvert le **Virtual Network Editor** de VMware pour vérifier les réseaux disponibles. VMnet8 est en mode NAT, avec le DHCP activé, sur le sous-réseau `192.168.99.0` :

![Virtual Network Editor — VMnet1 et VMnet8](images/01-vmware-virtual-network-editor.png)

![VMnet8 en mode NAT, sous-réseau 192.168.99.0/24](images/02-vmnet8-nat-settings.png)

## Repérer la plage DHCP

Point important : les adresses statiques ne doivent jamais tomber dans la plage distribuée par le DHCP, sinon une autre VM pourrait recevoir la même adresse. Dans les paramètres DHCP de VMnet8, la plage va de `192.168.99.128` à `192.168.99.254` :

![Plage DHCP de VMnet8 : 192.168.99.128 à 192.168.99.254](images/03-vmnet8-dhcp-range.png)

J'ai donc réservé des adresses **en dehors** de cette plage :

| Machine | Adresse |
|---|---|
| DC01 | `192.168.99.10` |
| Ubuntu / Splunk | `192.168.99.20` |
| Windows 10 | DHCP |
| Kali Linux | `192.168.99.133` |

La passerelle du réseau NAT est `192.168.99.2`.

## État de départ des machines

Au départ, toutes les machines reçoivent une adresse du DHCP. L'Ubuntu Server avait `192.168.99.132` :

![Ubuntu — adresse DHCP initiale 192.168.99.132](images/04-ubuntu-ip-before-static.png)

Le Windows Server avait `192.168.99.128` :

![Windows Server — adresse DHCP initiale](images/05-windows-server-ipconfig-dhcp.png)

Et le poste Windows 10 `192.168.99.130` :

![Windows 10 — adresse DHCP](images/06-windows10-ipconfig-dhcp.png)

## Résultat

Le réseau est identifié et le plan d'adressage est fixé. Il reste à donner une adresse fixe au futur contrôleur de domaine et au serveur Splunk : c'est l'objet des parties 2 et 3.
