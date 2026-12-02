# Partie 7 — Stratégies d'audit et GPO

Par défaut, beaucoup d'événements de sécurité Windows ne sont **pas** enregistrés. Sans audit, pas de journaux — et sans journaux, pas de détection.

## État par défaut

Dans la stratégie d'audit, les sous-catégories liées aux connexions étaient toutes **Non configuré** :

![Sous-catégories d'audit non configurées](images/34-audit-policy-logon-subcategories.png)

## Activer l'audit

Sur le poste Windows, audit des connexions réussies et échouées :

```powershell
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

Sur DC01, j'ai créé une GPO dédiée, **SOC-Audit-Policy**, pour activer :

- l'audit des connexions (réussies et échouées) ;
- l'audit de la gestion des comptes ;
- l'audit de la gestion des groupes de sécurité ;
- la stratégie de verrouillage de compte : **5 échecs, 15 minutes**.

![GPO SOC-Audit-Policy — stratégies de comptes](images/35-soc-audit-policy-gpo.png)

En créant le compte de test `soc.test`, la stratégie de mot de passe du domaine s'est appliquée et a refusé un mot de passe trop faible — preuve que les GPO sont bien actives :

![Mot de passe refusé par la stratégie du domaine](images/36-password-policy-error-soc-test.png)

## Vérification dans Splunk

Une fois l'audit actif, de nouveaux Event IDs apparaissent pour DC01 et Windows 10 (4624, 4625, 4720, 4738, 4768, 4769…) :

```spl
index=main sourcetype=WinEventLog:Security
| stats count by host, sourcetype, EventCode
```

![Event IDs de sécurité reçus par machine](images/37-security-event-ids-by-host.png)

## Événements importants

| Event ID | Signification |
|---|---|
| `4624` | Connexion réussie |
| `4625` | Échec de connexion |
| `4672` | Privilèges spéciaux attribués |
| `4720` | Création d'un compte |
| `4728` / `4732` | Ajout à un groupe |
| `4729` / `4733` | Retrait d'un groupe |
| `4740` | Compte verrouillé |

## Résultat

Les événements de sécurité utiles sont maintenant générés et envoyés à Splunk. On peut écrire les détections.
