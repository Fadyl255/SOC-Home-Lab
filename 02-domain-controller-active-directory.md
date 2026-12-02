# Partie 2 — Contrôleur de domaine et Active Directory

Le Windows Server 2022 va devenir `DC01`, le contrôleur de domaine du laboratoire. Il fournira Active Directory et le DNS du domaine `soc.lab`.

## Renommer le serveur

Le serveur portait un nom générique (`SERVER-25`) :

![Nom d'hôte d'origine : SERVER-25](images/07-server-hostname-before-rename.png)

Je l'ai renommé en `DC01` depuis les propriétés système, avant toute promotion (renommer un contrôleur de domaine après coup est beaucoup plus délicat) :

![Renommage de l'ordinateur en DC01](images/08-rename-server-dc01.png)

Après redémarrage, `hostname` confirme le nouveau nom :

![Vérification : hostname renvoie DC01](images/09-hostname-dc01-verification.png)

## Adresse IP fixe

Un contrôleur de domaine doit avoir une adresse stable, puisque tous les postes l'utiliseront comme serveur DNS. Au départ, la carte était en obtention automatique :

![Propriétés IPv4 avant la configuration statique](images/10-ipv4-properties-before-static.png)

Je l'ai configurée ainsi :

```text
Adresse IP : 192.168.99.10
Masque     : 255.255.255.0
Passerelle : 192.168.99.2
DNS        : 192.168.99.2   (temporaire, avant la promotion)
```

## Installation d'AD DS

Depuis le Gestionnaire de serveur, j'ai ajouté le rôle **Services de domaine Active Directory** avec ses outils d'administration :

![Installation du rôle AD DS sur DC01](images/11-ad-ds-role-installation.png)

Puis j'ai promu le serveur en contrôleur de domaine d'une **nouvelle forêt** :

```text
Forêt       : soc.lab
Nom NetBIOS : SOC
```

Après le redémarrage, le DNS de DC01 pointe vers lui-même (`127.0.0.1`). Vérification :

```powershell
Get-ADDomain
nslookup dc01.soc.lab
```

## Organisation de l'annuaire

| OU | Contenu |
|---|---|
| `Workstations` | `DESKTOP-QA4NGFE` |
| `SOC-Users` | compte de test `soc.test` |
| `Domain Controllers` | `DC01` |

Un groupe de test, `SOC-Test-Group1`, servira aux scénarios de modification de groupe (partie 9).

## Joindre Windows 10 au domaine

Le poste Windows 10 garde son IP en DHCP, mais son DNS doit pointer vers DC01, sinon il ne trouve pas le domaine :

```text
DNS préféré : 192.168.99.10
```

Vérification que le contrôleur est visible, puis jonction au domaine `soc.lab` :

```cmd
nltest /dsgetdc:soc.lab
whoami
```

## Résultat

Le domaine `soc.lab` existe, DC01 répond en DNS et le poste Windows 10 en est membre. Prochaine étape : le serveur Splunk.
