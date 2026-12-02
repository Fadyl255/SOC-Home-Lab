# Publication GitHub

## Vérifications avant publication

- Aucun mot de passe dans les fichiers.
- Aucun token ou secret dans les captures.
- Aucun fichier `.vmdk`, `.vdi`, `.ova`, `.iso`, `.msi` ou `.deb` dans le dépôt.
- Les noms personnels et données sensibles sont retirés des captures publiques.
- Les identifiants sont remplacés par des exemples.
- Le fichier `.gitignore` est présent.

## Initialisation locale

Depuis le dossier du projet :

```powershell
git init
git add README.md docs spl .gitignore
git status
git commit -m "Document SOC home lab"
```

Ajouter ensuite le dépôt distant GitHub fourni par l’utilisateur :

```powershell
git remote add origin <URL_DU_DEPOT>
git branch -M main
git push -u origin main
```

Ne jamais mettre un mot de passe GitHub directement dans une commande ou un fichier.
