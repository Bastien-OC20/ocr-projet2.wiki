# Overview

 L’objectif des hooks (crochets) est simple : il s’agit de fournir des enrobages à certaines commandes pour permettre l’injection de scripts (Bash, Node.js, Perl, Python, PHP…). 

De cette manière nous pouvons automatiser et donc fiabiliser une partie du travail côté client (machine de l’utilisateur) mais aussi côté serveur.

Dans mon cas, les hooks locaux n’ont pas une vocation de contrôle, mais plutôt de soutien.

## Installation des hooks

Dans le dossier .git du projet se trouve un dossier hook. Pour mon Projet, j'ai modifié 4 fichiers dans le dossier hooks :

- **prepare-commit-msg** (permet de definir le template de message utiliser via git commit) :
                 #!/bin/sh

                 if [ -z $2 ]
                    then
                       echo > $1
                       echo "# Each commit message consists of a header, a body and a footer." >> $1
                       echo "# Header format is of the following “<type>(<scope>): <subject>” (scope is optional)" >> $1
                       echo "# exemple -> :build:(npm) update linter version"
                       echo >> $1
                       echo "# Available types" >> $1
                       echo "# :init: -> Project initiation" >> $1
                       echo "# :revert: -> Reverts a previous commit (same header as prev commit & SHA in body)" >> $1
                       echo "# :build: -> Changes that affect the build system or external dependencies" >> $1
                       echo "# :docs: -> Documentation only changes" >> $1
                       echo "# :feat: -> A feature" >> $1
                       echo "# :fix: -> A bug fix" >> $1
                       echo "# :perf: -> A code change that improves performance" >> $1
                       echo "# :refactor: -> A code change that neither fixes a bug nor adds a feature" >> $1
                       echo "# :style: -> Changes that do not affect the meaning of the code" >> $1
                       echo "# :test: -> Adding missing tests or correcting existing tests" >> $1
                    fi

- **commit-msg** (permet de remplacer des mots clefs du message du commit): 

                   #!/bin/sh

                        msg=`cat $1`

                        msg=`echo "$msg" | sed 's/:init:/⏳/'`
                        msg=`echo "$msg" | sed 's/:revert:/✋/'`
                        msg=`echo "$msg" | sed 's/:build:/📦/'`
                        msg=`echo "$msg" | sed 's/:docs:/📚/'`
                        msg=`echo "$msg" | sed 's/:feat:/✨/'`
                        msg=`echo "$msg" | sed 's/:fix:/🐛/'`
                        msg=`echo "$msg" | sed 's/:perf:/🚀/'`
                        msg=`echo "$msg" | sed 's/:refactor:/🔨/'`
                        msg=`echo "$msg" | sed 's/:style:/🎨/'`
                        msg=`echo "$msg" | sed 's/:test:/🔬/'`

                        echo "$msg" > $1

**commit-msg** (permet de remplacer des mots clefs du message du commit) :

- **pre-commit** (permet de refuser un commit selon des critéres ex: présence de console.log, var_dump)

                        #!/bin/sh
                        #
                        # An example hook script to verify what is about to be committed.
                        # Called by git-commit with no arguments.  The hook should
                        # exit with non-zero status after issuing an appropriate message if
                        # it wants to stop the commit.
                        #
                        # To enable this hook, make this file executable.

                        # Check :
                        # - Lines you introduce should not have trailing whitespace.
                        # - an indentation that has SP before a TAB.
                        # - merge conflict not resolved
                        # - there is a dump or console.log function

                        # You can use "git commit -n" to skip this verifications

                        if git-rev-parse --verify HEAD 2>/dev/null
                        then
                            git-diff-index -p -M --cached HEAD --
                        else
                            # NEEDSWORK: we should produce a diff with an empty tree here
                            # if we want to do the same verification for the initial import.
                            :
                        fi |
                        perl -e '
                            my $found_bad = 0;
                            my $filename;
                            my $reported_filename = "";
                            my $lineno;
                            sub bad_line {
                                my ($why, $line) = @_;
                                if (!$found_bad) {
                                    print STDERR "*\n";
                                    print STDERR "* You have some suspicious patch lines:\n";
                                    print STDERR "*\n";
                                    $found_bad = 1;
                                }
                                if ($reported_filename ne $filename) {
                                    print STDERR "* In $filename\n";
                                    $reported_filename = $filename;
                                }
                                print STDERR "* $why (line $lineno)\n";
                                print STDERR "$filename:$lineno:$line\n";
                            }
                            $last_line = "";
                            while (<>) {
                                if (m|^diff --git a/(.*) b/\1$|) {
                                    $filename = $1;
                                    next;
                                }
                                if (/^@@ -\S+ \+(\d+)/) {
                                    $lineno = $1 - 1;
                                    next;
                                }
                                if (/^ |\+/) {
                                    if(($last_line . $_) =~ m/,[\s+]*}/) {
                                    bad_line("trailing comma", $last_line . $_);
                                    } $last_line = $_;
                                }
                                if (/^ /) {
                                    $lineno++;
                                    next;
                                }
                                if (s/^\+//) {
                                    $lineno++;
                                    chomp;
                                    if (/\s$/) {
                                        bad_line("trailing whitespace", $_);
                                    }
                                    if (/^\s* \t/) {
                                        bad_line("indent SP followed by a TAB", $_);
                                    }
                                    if (/^([<>])\1{6} |^={7}$/) {
                                        bad_line("unresolved merge conflict", $_);
                                    }
                                    if (/console\.log/) {
                                        bad_line("console logging left in", $_);
                                    }
                                    if (/dump\(/) {
                                        bad_line("dump() méthod left in", $_);
                                    }
                                }
                            }
                            exit($found_bad);
                        '

- **pre-push** (permet de refuser un push sur master ou si un commit contient le mot wip) :
                        #!/bin/sh

                        # An example hook script to verify what is about to be pushed.  Called by "git
                        # push" after it has checked the remote status, but before anything has been
                        # pushed.  If this script exits with a non-zero status nothing will be pushed.
                        #
                        # This hook is called with the following parameters:
                        #
                        # $1 -- Name of the remote to which the push is being done
                        # $2 -- URL to which the push is being done
                        #
                        # If pushing without using a named remote those arguments will be equal.
                        #
                        # Information about the commits which are being pushed is supplied as lines to
                        # the standard input in the form:
                        #
                        #   <local ref> <local sha1> <remote ref> <remote sha1>
                        #
                        # This sample shows how to prevent push of commits where the log message starts
                        # with "WIP" (work in progress).

                        remote="$1"
                        url="$2"

                        z40=0000000000000000000000000000000000000000

                        while read local_ref local_sha remote_ref remote_sha
                        do
                            if [ "$local_sha" = $z40 ]
                            then
                                # Handle delete
                                :
                            else
                                if [ "$remote_sha" = $z40 ]
                                then
                                    # New branch, examine all commits
                                    range="$local_sha"
                                else
                                    # Update to existing branch, examine new commits
                                    range="$remote_sha..$local_sha"
                                fi

                                # Check for WIP commit
                                commit=`git rev-list -n 1 --grep '^WIP' "$range"`
                                if [ -n "$commit" ]
                                then
                                    echo >&2 "Found WIP commit in $local_ref, not pushing"
                                    exit 1
                                fi
                            fi
                        done

                        # This sample shows how to prevent push on master branch
                        protected_branch='master'
                        current_branch=$(git symbolic-ref HEAD | sed -e 's,.*/\(.*\),\1,')

                        if [ $protected_branch = $current_branch ]
                        then
                            read -p "You're about to push master, is that what you intended? [y|n] " -n 1 -r < /dev/tty
                            echo
                            if echo $REPLY | grep -E '^[Yy]$' > /dev/null
                            then
                                exit 0 # push will execute
                            fi
                            exit 1 # push will not execute
                        else
                            exit 0 # push will execute
                        fi


