# Overview
Cette page Wiki sert de guide pratique au paramétrage de Git. Elle recense les modifications que l'on peut ajouter à Git pour en faire un réseau social. 

## Installation des ssh key et gpg key
Cette méthode permet d'authentifier un PC à compte Github et d'éviter de devoir saisir votre compte et votre mot de passe à chaque fois que vous poussez vos données.

### Installation de la clé ssh
 
**Vérification des clés SSH de mon PC**
- **Étape 1:** Ouvrez le Terminal
- **Étape 2:** Tapez

      ls -al ~/.ssh
       # Un répertoire des votre listes des fichiers .ssh, si elles existent
Par défaut, les noms de fichiers des clés publiques sont l'un des suivants:

      id_dsa.pub
      id_ecdsa.pub
      id_ed25519.pub
      id_rsa.pub

### Générer une nouvelle clé SSH. Ajouter à ssh-agent

- **Étape 1:** Ouvrez le terminal
- **Étape 2:** Tapez ceci ci-dessous, en utilisant l'e-mail de votre compte GitHub

      ssh-keygen -t rsa -b 4096 -C "[your github's email]"
       # Crée une nouvelle clé ssh 
       # Génére un paire des clé rsa publique/privée.

- **Étape 3:** Il affichera ce texte et vous pouvez appuyer sur Entrer

         > Entrez un fichier dans lequel enregistrer la clé (/Users/you/.ssh/id_rsa): [Appuyez sur Entrer]

- **Étape 4:** Dans cette section, vous pouvez également appuyer sur Entrer ou saisir une phrase secrète sécurisée (plus d'informations sur la phrase secrète).

       > Entrez la phrase secrète (vide pour ne pas utiliser de phrase secrète): [Tapez une phrase secrète]
       > Entrez à nouveau la même phrase secrète: [Tapez à nouveau la phrase secrète]

### Ajout de la clé SSH à l'agent ssh

Voyons maintenant comment ajouter la clé SSH à ssh-agent.
Avant d'ajouter, vérifiez vos clés ssh ou générez une nouvelle clé.

- **Étape 1:** Assurez-vous que ssh-agent est activé

        # start the ssh-agent in the background
        eval "$(ssh-agent -s)"
        > Agent pid 59566

- **Étape 2:** Ajoutez votre clé SSH à ssh-agent.Si vous avez utilisé une clé SSH existante plutôt que de générer une nouvelle clé SSH, vous devez remplacer id_rsa dans la commande par le nom de votre fichier de clé privée existant.

       ssh-add ~/.ssh/id_rsa

### Comment ajouter la clé SSH au compte Github

- **Étape 1:** Connectez-vous au compte de votre Github. Dans le coin supérieur droit de n'importe quelle page, cliquez sur votre photo de profil, puis cliquez sur Paramètres.

- **Étape 2:** Dans la barre latérale des paramètres utilisateur, accédez aux clés SSH et GPG..

- **Étape 3:** Cliquez sur Nouvelle clé SSH.

- **Étape 4:** Tapez le Titre et votre Clé SSH

Vous pouvez obtenir votre clé ssh en tapant ci-dessous.

               cat .ssh/id_rsa.pub
               # quelque chose comme ça
               ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC5uy0aRcQkRDwBK0c+MRw4lnVwQW9qYKtMRdjHdHUwPYqV9c8jax ....

- **Étape 5:** puis appuyez sur Ajouter une clé SSH.

Vous avez maintenant ajouté la clé SSH de votre PC au compte de votre Github.


### Installation de la clé gpg 

- **Générer une clé** 

                $ gpg --full-generate-key
Plusieurs questions vont alors vous être posées :

Pour le type de clé, nous voulons une clé RSA and RSA, l'option 1.

Il faut choisir une taille en bits, nous prenons le maximum soit 4096 pour plus de sécurité.

Vous pouvez choisir une période de validité de la clé, personnellement je préfère ne pas mettre de date limite.

Confirmez les informations puis indiquez votre nom et votre email.

Terminez la configuration en tapant O puis entrer.

Définissez une passphrase forte et unique !

Votre clé est maintenant générée comme il devrait vous l'indiquer dans le retour.

- **Intégration avec Git**

Vous pouvez lister les clés avec la commande :

                 $ gpg --list-secret-keys --keyid-format LONG [email]

                 sec   rsa4064/8180D3DC11D47453 2018-11-11 [SC]
                       CA67091517BC824B498858CD8180D3DC11D47453
                 uid                 [ultimate] demodemo <demo@demo.fr>
                 ssb   rsa4064/BA579BCEB3343AB0 2018-11-11 [E]

Vous pouvez générer autant de clé que besoin, elles apparaîtront toutes dans cette liste. Vous pouvez rajouter un email à la fin de la commande pour filtrer uniquement les clés correspondant à cette adresse.

La partie qui nous intéresse est l'id de la clé, soit CA67091517BC824B498858CD8180D3DC11D47453 dans cet exemple.

C'est ce qui va nous permettre d'indiquer à Git comment faire le lien avec notre clé.

Pour gérer les clés GPG avec Git de façon globale :

                  $ git config --global gpg.program gpg
                  $ git config --global user.signingkey [key-id]
                  $ git config --global commit.gpgsign true # Optionnel

Remplacez [key-id] par l'id de la clé, dans mon cas CA67091517BC824B498858CD8180D3DC11D47453.


Pour éviter des problèmes de compatibilités avec GPG, nous devons indiquer dans une variable d'environnement qu'elle est l'output de notre terminal. Pour cela, nous pouvons rajouter en haut de notre ~/.zshrc ou ~/.bashrc :

                   export GPG_TTY=$(tty)

Désormais, dans un projet versionné, si vous essayez de faire un commit, Git va alors vous demander la passphrase que vous avez choisi pour cette clé en particulier. Une fois validé, le commit sera alors sauvegardé et signé.

Associer la clé à son compte Github ou Gitlab
Pour faire le lien entre la signature de votre commit et votre clé publique, Github ou Gitlab a besoin de connaitre votre clé publique que vous pouvez trouver avec cette commande :

                        $ gpg --armor --export [key-id]
                         -----BEGIN PGP PUBLIC KEY BLOCK-----

                           mQIJBFvospYBD+DlqSwnGncaMelPeY948Ek/yzyNUh0hSVOcHG6QORcOeQUZFTbV
                           MfE5f1mMckvGQZ8qSGQbW/mLOlkKxHMI6T7VGXhk0X/IbjnQAYeLN+CMTUxjNwaq
                           # ...
                           JZoICDtDf6/2QUoQVM/8n36pj5PzgLggWHAlifrF852Z0lDzfZt7EkTAYoYj9zPM
                           6m/Yhg2dkWMG36B37Hha0MEeew==
                           =rCa6
                           -----END PGP PUBLIC KEY BLOCK-----

Copiez tout le résultat, de -----BEGIN PGP PUBLIC KEY BLOCK----- à -----END PGP PUBLIC KEY BLOCK----- et ajoutez la clé sur votre compte Github dans Settings > SSH and GPG keys ou sur Gitlab dans Settings > GPG Keys.

- **Bonus : GPG agent**

Si vous avez mis une passphrase, Git va alors vous le demander à chaque commit. Ce n'est pas très pratique et cela va surtout vous décourager rapidement de vouloir signer vos commits.

Heureusement, il y a une solution. Comme pour les clés SSH, on peut utiliser un agent qui va garder la passphrase et la remplir pour vous le temps d'une session.

Pour lancer l'agent GPG en tâche de fond :

                   $ gpg-agent --daemon
On peut également surcharger la configuration par défaut pour choisir la durée de la session.

Pour cela, créez le fichier ~/.gnupg/gpg-agent.conf :

                   default-cache-ttl 28800
                   max-cache-ttl 28800
La durée est en seconde. Dans mon cas, la passphrase me sera demandée toutes les huit heures.

Relancez le gpg-agent pour prendre en compte les modifications :

                    $ gpg-agent --daemon --restart
Votre passphrase vous sera demandée une dernière fois pour la sauvegarder dans l'agent.

Désormais, vous devriez voir "Verified" dans la liste de vos commits
