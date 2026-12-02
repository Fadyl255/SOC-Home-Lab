# SOC Home Lab

Laboratoire SOC local construit avec VMware, VirtualBox, Windows Server, Windows 10, Ubuntu Server, Kali Linux, Active Directory et Splunk Enterprise.

## Objectif

Mettre en place un environnement réaliste permettant de centraliser les journaux, détecter des comportements suspects et documenter une investigation SOC.

## Architecture

```text
                         Réseau VMware VMnet8
                              192.168.99.0/24
                                      |
       +------------------------------+------------------------------+
       |                              |                              |
  DC01 / AD DS                    Ubuntu Server                   Windows 10
  192.168.99.10                   192.168.99.20                   DHCP
  soc.lab                         Splunk Enterprise                DESKTOP-QA4NGFE
       |                              |                              |
       +---------- Universal Forwarders -----------------------------+
                                      |
                                Kali Linux
                              192.168.99.133
```

## Machines

| Machine | Rôle | Adresse | Technologies |
|---|---|---:|---|
| DC01 | Contrôleur de domaine, DNS, journaux AD | `192.168.99.10` | Windows Server 2022, AD DS |
| Ubuntu Server | Serveur SIEM | `192.168.99.20` | Splunk Enterprise |
| Windows 10 | Poste utilisateur | DHCP | Domaine `soc.lab`, Universal Forwarder |
| Kali Linux | Machine de test et source Linux | `192.168.99.133` | Universal Forwarder, logs SSH |

## Domaine Active Directory

- Domaine : `soc.lab`
- Contrôleur : `DC01.soc.lab`
- DNS : `192.168.99.10`
- OU `Workstations` : contient `DESKTOP-QA4NGFE`
- OU `SOC-Users` : contient le compte de test `soc.test`
- Groupe de test : `SOC-Test-Group1`

## Collecte Splunk

Splunk Enterprise est accessible sur :

```text
http://192.168.99.20:8000
```

Les Universal Forwarders envoient les données vers :

```text
192.168.99.20:9997
```

Sources Windows collectées :

- `WinEventLog:Application`
- `WinEventLog:Security`
- `WinEventLog:System`

Sources Kali :

- événements SSH, notamment les échecs d’authentification.

## Détections réalisées

| Détection | Événement / source | Résultat |
|---|---|---|
| Échecs de connexion Windows | Event ID `4625` | Validée |
| Compte AD verrouillé | Event ID `4740` | Validée avec `soc.test` |
| Ajout à un groupe AD | Event ID `4728` ou `4732` | Validée |
| Suppression d’un groupe AD | Event ID `4729` ou `4733` | Validée |
| Connexion privilégiée | Event ID `4672` | Observée |
| Échecs SSH Kali | Journaux SSH Linux | Alerte active |

## Tableau de bord SOC

Le tableau de bord `SOC Overview` contient notamment :

- `Events by Host and Sourcetype`
- `Windows Failed Logons`
- `Locked Active Directory Accounts`
- `Kali Failed SSH Logins`
- `Events by Host`
- `Events Over Time`
- `Active Directory Group Changes`
- `Active Directory Account Changes`
- `Privileged Logons`

## Alertes

- `Brute Force - Windows Logon Failure`
- `Active Directory Group Change`
- `Privileged Logon Detected`
- `kali - failed ssh log`

Les alertes actuelles ajoutent les résultats aux alertes déclenchées Splunk. Les notifications e-mail ou webhook ne sont pas encore configurées.

## Scénarios de test réalisés

### Verrouillage d’un compte Active Directory

1. Création du compte `soc.test`.
2. Configuration du seuil de verrouillage à 5 tentatives.
3. Cinq mots de passe incorrects saisis depuis Windows 10.
4. Compte verrouillé par Active Directory.
5. Événement `4740` reçu dans Splunk.
6. Compte déverrouillé depuis DC01.

### Modification d’un groupe AD

1. Création de `SOC-Test-Group1`.
2. Ajout de `soc.test` au groupe.
3. Événement d’ajout reçu dans Splunk.
4. Retrait de `soc.test`.
5. Événement de suppression reçu dans Splunk.

### Échec SSH Kali

Les journaux d’échec SSH de Kali sont transmis à Splunk et l’alerte `kali - failed ssh log` est active.

## Documentation détaillée

- [Guide de reproduction](docs/setup-guide.md)
- [Architecture réseau](docs/architecture.md)
- [Active Directory](docs/active-directory.md)
- [Splunk](docs/splunk.md)
- [Détections SPL](docs/detections.md)
- [Scénarios de test](docs/test-scenarios.md)
- [Exploitation quotidienne](docs/operations.md)
- [Dépannage](docs/troubleshooting.md)
- [Preuves et captures](docs/evidence.md)
- [Publication GitHub](docs/github-publishing.md)

## Structure du dépôt

```text
.
├── README.md
├── docs/
│   ├── architecture.md
│   ├── active-directory.md
│   ├── splunk.md
│   ├── detections.md
│   ├── test-scenarios.md
│   └── hardening.md
├── spl/
│   ├── searches.spl
│   └── alerts.spl
└── evidence/
    └── captures organised by topic
```

## Sécurité et publication

Ne jamais publier : mots de passe, clés privées, tokens, adresses publiques sensibles, fichiers de licence ou exports contenant des données personnelles. Les identifiants utilisés dans le laboratoire doivent être remplacés par des exemples dans toute documentation publique.

## État du projet

Le socle du laboratoire, la collecte Windows/Linux, les principales détections et les tests de validation sont opérationnels. La prochaine phase consiste à finaliser les fichiers SPL, le durcissement et la publication GitHub.
