# Partie 9 — Scénarios de test

Une détection n'a de valeur que si on a vérifié qu'elle se déclenche. J'ai donc produit moi-même chaque type d'événement, de façon contrôlée, puis je l'ai cherché dans Splunk.

## Test 1 — Échec de connexion

1. Saisir un mauvais mot de passe sur Windows 10.
2. Vérifier localement l'événement `4625`.
3. Rechercher l'événement dans Splunk.
4. Vérifier le déclenchement de l'alerte `Brute Force - Windows Logon Failure`.

## Test 2 — Verrouillage de compte

1. Utiliser le compte de test `soc.test`.
2. Saisir cinq mots de passe incorrects depuis Windows 10 (seuil défini en partie 7).
3. Windows refuse la connexion : le compte est verrouillé.

![Message Windows : compte verrouillé](images/41-account-locked-out-message.png)

4. Rechercher `EventCode=4740` dans Splunk : DC01 a bien enregistré le verrouillage, et les cinq échecs de `soc.test` apparaissent dans les échecs de connexion.

![Compte verrouillé et échecs de connexion dans Splunk](images/42-locked-accounts-and-failed-logons.png)

5. Déverrouiller le compte depuis DC01.

## Test 3 — Changement de groupe AD

1. Ajouter `soc.test` au groupe `SOC-Test-Group1`.
2. Vérifier l'événement `4728` ou `4732` dans Splunk.
3. Retirer `soc.test` du groupe.
4. Vérifier l'événement `4729` ou `4733`.

## Test 4 — Échec SSH sur Kali

1. Produire un échec d'authentification SSH sur Kali.
2. Vérifier l'arrivée du journal dans Splunk.
3. Vérifier le déclenchement de l'alerte `kali - failed ssh log`.

## Résultat

| Test | Résultat |
|---|---|
| Échec de connexion (`4625`) | Validé |
| Verrouillage de compte (`4740`) | Validé |
| Ajout / retrait de groupe | Validé |
| Échec SSH Kali | Alerte active |
