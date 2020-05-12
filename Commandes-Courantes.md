# Overview
Cette page Wiki liste les commmandes Git les plus utilisées. Un aide mémoire pour débutant.

### Commandes Courantes  

**Déploiement du projet**

- Mettre a jour develop et master

            git pull

- Creer la branche release

            git checkout master
            git checkout -b release-v1.2.0

- Récuperer les modifications de dévelop en un seul commit

            git merge --no-ff develop -m "Release v1.2.0"

- Pousser la branche
              
            git push --set-upstream origin release-v1.2.0

- Créer une pull request avec "base" = master "compare" = release-v1.2.0 et la valider

- Mettre à jour master

            git checkout master
            git pull

- Ajout du tag sur master

            git tag v1.2.0

- Pousser le tag

            git push origin v1.2.0

- Récuperer les modifs de master sur develop

            git checkout develop
            git rebase master
            git push

### Memento
