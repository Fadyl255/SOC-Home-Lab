# Active Directory

## Configuration

- Nom du serveur : `DC01`
- Domaine : `soc.lab`
- DNS principal : `127.0.0.1` sur DC01
- Adresse DC01 : `192.168.99.10`

## Organisation

| OU | Contenu |
|---|---|
| `Workstations` | `DESKTOP-QA4NGFE` |
| `SOC-Users` | `soc.test` |
| `Domain Controllers` | `DC01` |

## Audit

Les stratégies suivantes ont été mises en place :

- audit des connexions réussies et échouées sur les postes ;
- audit de gestion des comptes ;
- audit de gestion des groupes de sécurité ;
- stratégie de verrouillage : 5 échecs, 15 minutes.

## Événements importants

- `4624` : connexion réussie
- `4625` : échec de connexion
- `4672` : privilèges spéciaux attribués
- `4720` : création d’un compte
- `4728` / `4732` : ajout à un groupe
- `4729` / `4733` : retrait d’un groupe
- `4740` : compte verrouillé
