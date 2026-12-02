# Construire un SOC Home Lab : Splunk, Active Directory et Kali Linux

Ce projet documente la construction, de A à Z, d'un laboratoire SOC local sous VMware Workstation. L'objectif : centraliser les journaux de plusieurs machines dans un SIEM, produire moi-même des événements suspects (échecs de connexion, verrouillage de compte, modification de groupe AD, échecs SSH) et vérifier comment ils apparaissent côté SOC dans Splunk.

Le laboratoire repose sur quatre machines virtuelles :

- **Un Ubuntu Server avec Splunk Enterprise**, la plateforme centrale de collecte et d'analyse des journaux (le SIEM).
- **Un Windows Server 2022 (`DC01`)**, promu contrôleur de domaine : il fournit Active Directory, le DNS et le domaine `soc.lab`.
- **Un poste Windows 10**, qui représente un utilisateur classique, joint au domaine et équipé du Splunk Universal Forwarder.
- **Une machine Kali Linux**, utilisée comme machine de test et comme source de journaux Linux (SSH).

L'architecture générale du laboratoire :

![Schéma d'architecture du laboratoire](images/00-lab-architecture-diagram.svg)

## Pourquoi ce projet

Lire de la documentation sur Active Directory ou la détection ne suffit pas : je voulais un environnement que j'ai construit moi-même, dans lequel je déclenche des événements réels et où je dois les retrouver dans Splunk, comme le ferait un analyste SOC. Ce dépôt est à la fois mon journal de construction et un guide pour toute personne qui veut monter un laboratoire similaire.

## Organisation de la documentation

Chaque partie couvre une étape de la construction, dans l'ordre où je l'ai réalisée. Je recommande de les suivre dans l'ordre : chaque partie suppose que les précédentes sont en place.

1. **[Partie 1 — Configuration du réseau VMware](01-vmware-network-configuration.md)**
   Préparer le réseau NAT VMnet8, repérer la plage DHCP et choisir des adresses statiques en dehors de cette plage.

2. **[Partie 2 — Contrôleur de domaine et Active Directory](02-domain-controller-active-directory.md)**
   Renommer le serveur en `DC01`, lui donner une IP fixe, installer AD DS et créer la forêt `soc.lab`.

3. **[Partie 3 — Installation de Splunk Enterprise sur Ubuntu](03-splunk-installation.md)**
   IP statique sur Ubuntu, téléchargement du paquet `.deb`, transfert par `scp` et installation de Splunk.

4. **[Partie 4 — Réception Splunk et Universal Forwarders](04-universal-forwarders.md)**
   Ouvrir le port de réception `9997` et installer le Universal Forwarder sur les machines Windows.

5. **[Partie 5 — Vérification de l'ingestion des données](05-splunk-data-ingestion.md)**
   Configurer `inputs.conf` et confirmer que DC01 et Windows 10 envoient bien leurs journaux.

6. **[Partie 6 — Intégration de Kali Linux](06-kali-linux-integration.md)**
   Remettre Kali sur le bon réseau, vérifier les VMware Tools et envoyer ses journaux vers Splunk.

7. **[Partie 7 — Stratégies d'audit et GPO](07-audit-policies-gpo.md)**
   Activer l'audit des connexions, des comptes et des groupes, et définir la stratégie de verrouillage.

8. **[Partie 8 — Détections SPL et alertes](08-detections-and-alerts.md)**
   Écrire les recherches SPL et créer les alertes Splunk.

9. **[Partie 9 — Scénarios de test](09-test-scenarios.md)**
   Déclencher volontairement les événements et vérifier qu'ils sont détectés.

10. **[Partie 10 — Tableau de bord SOC](10-soc-dashboard.md)**
    Le tableau de bord `SOC Overview` qui rassemble toutes les détections.

11. **[Partie 11 — Exploitation et dépannage](11-operations-and-troubleshooting.md)**
    Contrôles quotidiens, procédures de réponse et problèmes rencontrés.

Toutes les recherches SPL sont également regroupées dans [`spl/searches.spl`](spl/searches.spl).

## Environnement

- **Hyperviseur :** VMware Workstation — réseau NAT VMnet8 `192.168.99.0/24`, passerelle `192.168.99.2`
- **SIEM :** Splunk Enterprise 10.6.2.5 sur Ubuntu Server (`192.168.99.20`, web `:8000`, réception `:9997`)
- **Contrôleur de domaine :** Windows Server 2022, AD DS + DNS (`DC01`, `192.168.99.10`)
- **Domaine :** `soc.lab`, OU `Workstations` et `SOC-Users`, compte de test `soc.test`, groupe `SOC-Test-Group1`
- **Poste utilisateur :** Windows 10 `DESKTOP-QA4NGFE` (DHCP, DNS `192.168.99.10`)
- **Machine de test :** Kali Linux (`192.168.99.133`), journaux SSH
- **Collecte :** Splunk Universal Forwarder 10.6.2.5 — `WinEventLog:Application`, `Security`, `System` + journaux Linux

## Détections réalisées

| Détection | Événement / source | Résultat |
|---|---|---|
| Échecs de connexion Windows | Event ID `4625` | Validée |
| Compte AD verrouillé | Event ID `4740` | Validée avec `soc.test` |
| Ajout à un groupe AD | Event ID `4728` / `4732` | Validée |
| Retrait d'un groupe AD | Event ID `4729` / `4733` | Validée |
| Connexion privilégiée | Event ID `4672` | Observée |
| Échecs SSH Kali | Journaux SSH Linux | Alerte active |

## État du projet

Le socle du laboratoire, la collecte Windows/Linux, les principales détections et les tests de validation sont opérationnels. Prochaines étapes : ajouter Sysmon sur les postes Windows, configurer les notifications d'alertes (e-mail/webhook) et documenter des scénarios d'attaque depuis Kali.

> **Sécurité :** aucun mot de passe, token, clé ou fichier de licence n'est publié dans ce dépôt. Les comptes visibles sont des comptes de test du laboratoire.
