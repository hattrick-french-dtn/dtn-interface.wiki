## Travail avec Github

### Prérequis
Avoir un ensemble permettant le développement en PHP.
+ un serveur LAMP, WAMP, MAMP ou LEMP, WEMP, MEMP
+ récupérer via une demande aux admins du groupe un dump de la base de données
+ un éditeur texte

### Cloner le repo et créer un fork
Pour ajouter une clef SSH, il suffit de suivre les étpes ici : https://help.github.com/en/articles/adding-a-new-ssh-key-to-your-github-account.

Après avoir ajouté votre clef SSH sur Gitlab vous pouvez cloner le repo en local (je vous conseille Git Bash sur Windows) :
```sh
git clone git@github.com:hattrick-french-dtn/dtn-interface.git hattrick # Crée une copie locale du projet dans le dossier hattrick
cd hattrick

```
Vous pouvez ensuite forker le projet, via l'option Github. Pour le faire également en local et vérifier, voici les commandes à saisir :
```sh
git clone NOM_UTILISATEUR git@github.com:NOM_UTILISATEUR/dtn-interface.git 
git remote add NOM_UTILISATEUR git@github.com:NOM_UTILISATEUR/dtn-interface.git
git remote -v
git fetch NOM_UTILISATEUR
```

Le projet utilise des projets référencés en des sous-modules. Il est nécessaire de les récupérer pour exécuter le code sur votre serveur local.
```sh
git submodule init
git submodule update
```

Voilà, vous êtes prêt.

### Travailler avec les branches
Depuis la branche master, voici comment créer une branche et pousser des modifs :
```sh
git checkout -b Mabranche # Crée une nouvelle branche Mabranche depuis la branche actuelle (placez-vous sur master dans la plupart des cas)

* vous faites vos modifs *

git add fichiersmodifiés # Ajoute vos fichiers modifiés pour un commit
git commit
git push Nom_Utilisateur mabranche # Pousse mabranche modifiée sur votre fork en ligne
```

Si vous travaillez depuis le site Github, vous pouvez simplement modifier les fichiers depuis votre fork, les enregistrer sur une branche, et vous arrivez au même résultat.

Il ne vous reste plus qu'à créer une Pull Request de votre branche vers Master, en explicitant vos modifications. Un administrateur se chargera de tester puis valider vos modifications.

Il est possible de faire plusieurs commits par PR (un commit par modification mineure que vous pouvez expliquer en une ligne est une bonne pratique).

### Utiliser les Issues
Quelques règles de bon fonctionnement pour les Issues :
- Une issue par problème
- On référence chaque PR à l'Issue à laquelle elle est liée en commentant #idIssue sous la PR
- Lorsqu'une Issue est résolue, on la clôture.


