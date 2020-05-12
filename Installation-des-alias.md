# Overview

Les alias permettent de créer des commandes plus courtes, qui sont mappées à celles plus longues. Ils optimisent les workflows en limitant le nombre de frappes nécessaires pour exécuter une commande.

### Installation des alias

Dans le répertoire utilisateur de votre ordinateur sur trouve 2 fichiers :

- **.bashrc** (Le fichier .bashrc permet à l’utilisateur de personnaliser son shell: affichage de la date, gestion de l'historique, etc..) :

             export GPG_TTY=$(tty)
             alias www='cd C:/wamp64/www/OpenClassrooms_project2'
             alias lisa='ls -lisa'
             alias refresh='source ~/.bashrc'
             alias galias='git config --list | findstr "alias"'
             alias home='cd ~'

- **.gitconfig** (Il permet de voir et modifier les variables de configuration qui contrôlent tous les aspects de l’apparence et du comportement de Git) :

             [core]
             autocrlf = true
             safecrlf = false
             editor = 'D:/Program Files (x86)/Notepad++/notepad++.exe' -multiInst -notabbar -nosession -noPlugin

             [push]
             default = current
                        
             [pull]
             default = current
             rebase = true
                        
             [alias]
             adda = add --all
             diffs = diff --staged
             st = status
             ch = checkout

             ###### Branche ######
             br = branch
             bra = branch --all

             ###### Log ######
             #Show commit from all branches
             lga = log --graph --pretty=format:'%Cgreen%h%Creset -%C(yellow)%d%C(cyan) %s %Creset(%cr) %Cred<%an>%Creset' --abbrev-commit --date=relative --all

             #Show commit from current branch
             lg = log --graph --pretty=format:'%Cgreen%h%Creset -%C(yellow)%d%C(cyan) %s %Creset(%cr) %Cred<%an>%Creset' --abbrev-commit --date=relative

             #Show commit from current branch without merge request
             lgn = lg --no-merges

             #Show commit from current branch and display full message
             lgf= lg --pretty=full

             ###### Remote ######
             #Show remote info
             info = remote show origin

             ###### Config ######
             #Show git config info
             confa = config --global --list
             conf = config --list

             ###### Commit info ######
             #Show history's commit for file
             history = log --follow --
             detail = log --follow -p --

              #Show commit's files
              files = show --name-only
              #Search in commit message
              #git log --grep="731" --no-merges

              ###### Tag ######
              #Show tags with version and date, order by version asc
              tagd = tag --format='%(creatordate:short)%09%(refname:strip=2)' --sort version:refname

              #Show log with tag
              tagl = log --tags --decorate --simplify-by-decoration --oneline
                        
              ###### editor ######
              #open document on notepad++
              notepad="D:/Program Files (x86)/Notepad++/notepad++.exe"
                        
                        
              [filter "lfs"]
              clean = git-lfs clean -- %f
              smudge = git-lfs smudge -- %f
              process = git-lfs filter-process
              required = true
              [gpg]
              program = gpg
              [commit]
              gpgsign = true

