# Git Hook

L’objectif des hooks (crochets) est simple : il s’agit de fournir des enrobages à certaines commandes pour permettre l’injection de scripts (Bash, Node.js, Perl, Python, PHP…). 
De cette manière nous pouvons automatiser et donc fiabiliser une partie du travail côté client (machine de l’utilisateur) mais aussi côté serveur.
Dans mon cas, les hooks locaux n’ont pas une vocation de contrôle, mais plutôt de soutien.
Dans le dossier .git du projet se trouve un dossier hook. Pour mon Projet, j'ai modifié 4 hooks :

                ## prepare-commit-msg (permet de definir le template de message utiliser via git commit) :
                        `#!/bin/sh`

                        `if [ -z  ]`
                        `then`
                            `echo > `
                            `echo "# Each commit message consists of a header, a body and a footer." >> `
                            `echo "# Header format is of the following “<type>(<scope>): <subject>” (scope is   optional)" >> `
                            `echo "# exemple -> :build:(npm) update linter version"`
                            `echo >> `
                            `echo "# Available types" >> `
                            `echo "# :init: -> Project initiation" >> `
                            `echo "# :revert: -> Reverts a previous commit (same header as prev commit & SHA in body)" >> `
                            `echo "# :build: -> Changes that affect the build system or external dependencies" >> `
                            `echo "# :docs: -> Documentation only changes" >> `
                            `echo "# :feat: -> A feature" >> `
                            `echo "# :fix: -> A bug fix" >> `
                            `echo "# :perf: -> A code change that improves performance" >> `
                            `echo "# :refactor: -> A code change that neither fixes a bug nor adds a feature" >> `
                            `echo "# :style: -> Changes that do not affect the meaning of the code" >> `
                            `echo "# :test: -> Adding missing tests or correcting existing tests" >> `
                        `fi`

                 ## commit-msg (permet de remplacer des mots clefs du message du commit) :
                        `#!/bin/sh`

                        `msg=`cat ``

                        `msg=`echo "$msg" | sed 's/:init:/🌌/'``
                        `msg=`echo "$msg" | sed 's/:revert:/🎱/'``
                        `msg=`echo "$msg" | sed 's/:build:/📦/'``
                        `msg=`echo "$msg" | sed 's/:docs:/🎓/'``
                        `msg=`echo "$msg" | sed 's/:feat:/💎/'``
                        `msg=`echo "$msg" | sed 's/:fix:/🚑/'``
                        `msg=`echo "$msg" | sed 's/:perf:/🚀/'``
                        `msg=`echo "$msg" | sed 's/:refactor:/🦄/'``
                        `msg=`echo "$msg" | sed 's/:style:/🌈/'``
                        `msg=`echo "$msg" | sed 's/:test:/🏅/'``

                        `echo "$msg" > `



                 ## pre-commit (permet de refuser un commit selon des critéres ex: présence de console.log, var_dump)

                        ``#!/bin/sh``
                        ``#``
                        ``# An example hook script to verify what is about to be committed.``
                        ``# Called by git-commit with no arguments.  The hook should``
                        ``# exit with non-zero status after issuing an appropriate message if``
                        ``# it wants to stop the commit.``
                        ``#``
                        ``# To enable this hook, make this file executable.``

                        ``# Check :``
                        ``# - Lines you introduce should not have trailing whitespace.``
                        ``# - an indentation that has SP before a TAB.``
                        ``# - merge conflict not resolved``
                        ``# - there is a dump or console.log function``

                        ``# You can use "git commit -n" to skip this verifications``

                        ``if git-rev-parse --verify HEAD 2>/dev/null``
                        ``then``
                            ``git-diff-index -p -M --cached HEAD --``
                        ``else``
                            ``# NEEDSWORK: we should produce a diff with an empty tree here``
                            ``# if we want to do the same verification for the initial import.``
                            ``:``
                        ``fi |``
                        ``perl -e '``
                            ``my $found_bad = 0;``
                            ``my $filename;``
                            ``my $reported_filename = "";``
                            ``my $lineno;``
                            ``sub bad_line {``
                                ``my ($why, $line) = @_;``
                                ``if (!$found_bad) {``
                                    ``print STDERR "*\n";``
                                    ``print STDERR "* You have some suspicious patch lines:\n";``
                                    ``print STDERR "*\n";``
                                    ``$found_bad = 1;``
                                ``}``
                                ``if ($reported_filename ne $filename) {``
                                    ``print STDERR "* In $filename\n";``
                                    ``$reported_filename = $filename;``
                                ``}``
                                ``print STDERR "* $why (line $lineno)\n";``
                                ``print STDERR "$filename:$lineno:$line\n";``
                            ``}``
                            ``$last_line = "";``
                            ``while (<>) {``
                                ``if (m|^diff --git a/(.*) b/\1$|) {``
                                    ``$filename = ;``
                                    ``next;``
                                ``}``
                                ``if (/^@@ -\S+ \+(\d+)/) {``
                                    ``$lineno =  - 1;``
                                    ``next;``
                                ``}``
                                ``if (/^ |\+/) {``
                                    ``if(($last_line . $_) =~ m/,[\s+]*}/) {``
                                    ``bad_line("trailing comma", $last_line . $_);``
                                    ``} $last_line = $_;``
                                ``}``
                                ``if (/^ /) {``
                                    ``$lineno++;``
                                    ``next;``
                                ``}``
                                ``if (s/^\+//) {``
                                    ``$lineno++;``
                                    ``chomp;``
                                    ``if (/\s$/) {``
                                        ``bad_line("trailing whitespace", $_);``
                                    ``}``
                                    ``if (/^\s* \t/) {``
                                        ``bad_line("indent SP followed by a TAB", $_);``
                                    ``}``
                                    ``if (/^([<>])\1{6} |^={7}$/) {``
                                        ``bad_line("unresolved merge conflict", $_);``
                                    ``}``
                                    ``if (/console\.log/) {``
                                        ``bad_line("console logging left in", $_);``
                                    ``}``
                                    ``if (/dump\(/) {``
                                        ``bad_line("dump() méthod left in", $_);``
                                    ``}``
                                ``}``
                            ``}``
                            ``exit($found_bad);``
                        ``'``
