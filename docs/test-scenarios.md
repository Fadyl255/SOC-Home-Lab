# Scénarios de test

## Test 1 — Échec de connexion

1. Produire un échec de connexion contrôlé sur Windows 10.
2. Vérifier localement l’événement `4625`.
3. Rechercher l’événement dans Splunk.
4. Vérifier l’alerte `Brute Force - Windows Logon Failure`.

## Test 2 — Verrouillage de compte

1. Utiliser le compte de test `soc.test`.
2. Effectuer cinq tentatives incorrectes.
3. Vérifier le verrouillage du compte.
4. Rechercher `EventCode=4740` dans Splunk.
5. Déverrouiller le compte depuis DC01.

## Test 3 — Changement de groupe

1. Ajouter `soc.test` à `SOC-Test-Group1`.
2. Vérifier l’événement `4728` ou `4732`.
3. Retirer `soc.test`.
4. Vérifier l’événement `4729` ou `4733`.

## Test 4 — Échec SSH

1. Produire un échec SSH contrôlé sur Kali.
2. Vérifier l’arrivée du journal dans Splunk.
3. Vérifier l’alerte `kali - failed ssh log`.
