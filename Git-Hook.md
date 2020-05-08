# Git Hook

L’objectif des hooks (crochets) est simple : il s’agit de fournir des enrobages à certaines commandes pour permettre l’injection de scripts (Bash, Node.js, Perl, Python, PHP…). 
De cette manière nous pouvons automatiser et donc fiabiliser une partie du travail côté client (machine de l’utilisateur) mais aussi côté serveur.
Dans mon cas, les hooks locaux n’ont pas une vocation de contrôle, mais plutôt de soutien.
Dans le dossier .git du projet se trouve un dossier hook. Pour mon Projet, j'ai modifié 4 hooks :

 ## prepare-commit-msg 
(permet de definir le template de message utiliser via git commit) :

`*#!/bin/sh`

`*if [ -z  ]`
`*then`
`*    echo > `
`*    echo "# Each commit message consists of a header, a body and a footer." >> `
`*    echo "# Header format is of the following “<type>(<scope>): <subject>” (scope is optional)" >> `
`*    echo "# exemple -> :build:(npm) update linter version"`
`*    echo >> `
`*    echo "# Available types" >> `
`*    echo "# :init: -> Project initiation" >> `
`*    echo "# :revert: -> Reverts a previous commit (same header as prev commit & SHA in body)" >> `
`*    echo "# :build: -> Changes that affect the build system or external dependencies" >> `
`*    echo "# :docs: -> Documentation only changes" >> `
`*    echo "# :feat: -> A feature" >> `
`*    echo "# :fix: -> A bug fix" >> `
`*    echo "# :perf: -> A code change that improves performance" >> `
`*    echo "# :refactor: -> A code change that neither fixes a bug nor adds a feature" >> `
`*    echo "# :style: -> Changes that do not affect the meaning of the code" >> `
`*    echo "# :test: -> Adding missing tests or correcting existing tests" >> `
`*fi`

