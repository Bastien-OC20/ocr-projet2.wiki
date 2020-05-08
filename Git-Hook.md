# Git Hook

L’objectif des hooks (crochets) est simple : il s’agit de fournir des enrobages à certaines commandes pour permettre l’injection de scripts (Bash, Node.js, Perl, Python, PHP…). 
De cette manière nous pouvons automatiser et donc fiabiliser une partie du travail côté client (machine de l’utilisateur) mais aussi côté serveur.
Dans mon cas, les hooks locaux n’ont pas une vocation de contrôle, mais plutôt de soutien.
Dans le dossier .git du projet se trouve un dossier hook. Pour mon Projet, j'ai modifié 4 hooks :

 ## prepare-commit-msg 
(permet de definir le template de message utiliser via git commit) :



