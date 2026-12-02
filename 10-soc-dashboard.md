# Partie 10 — Tableau de bord SOC

Pour avoir une vue d'ensemble sans relancer chaque recherche, j'ai regroupé les détections dans un tableau de bord Splunk : **SOC Overview**.

## Panneaux

- `Events by Host and Sourcetype`
- `Windows Failed Logons`
- `Locked Active Directory Accounts`
- `Kali Failed SSH Logins`
- `Events by Host`
- `Events Over Time`
- `Active Directory Group Changes`
- `Active Directory Account Changes`
- `Privileged Logons`

## Aperçu

Le haut du tableau de bord : volume d'événements par machine et par source, et échecs de connexion par machine :

![Tableau de bord SOC Overview](images/43-soc-overview-dashboard.png)

L'évolution du nombre d'événements dans le temps, par heure, permet de repérer les pics d'activité (ici le 1er décembre à 16 h, au moment des tests) :

![Événements dans le temps, par heure](images/44-events-over-time-hourly.png)

La même vue avec un intervalle de 15 minutes :

![Événements dans le temps, par 15 minutes](images/45-events-over-time-15min.png)

## Limite rencontrée

Avec autant de panneaux lancés en même temps, Splunk a atteint sa limite de recherches simultanées et certains panneaux affichaient « Search not executed » :

![Erreur de recherches simultanées dans le tableau de bord](images/46-dashboard-concurrent-search-error.png)

La solution est détaillée dans la [partie 11](11-operations-and-troubleshooting.md).
