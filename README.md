# minishell — Resume du projet

**Resume**
Ce projet consiste a recreer un mini shell en C, capable de lire une ligne de commande, de la parser, puis d'executer des commandes avec pipes, redirections et variables d'environnement. Le but est de comprendre le fonctionnement d'un shell UNIX de bout en bout.

**Exigences**
- Lire les commandes avec `readline` et gerer l'historique.
- Lexer et parser la ligne (mots, quotes, operateurs, pipes).
- Executer des commandes internes et externes.
- Supporter les redirections `<`, `>`, `>>`, et heredoc `<<`.
- Gerer les signaux (Ctrl+C, Ctrl+\) de facon correcte.

**Architecture (pipeline complet)**
- **Input**: lecture de la ligne et gestion des quotes non fermees.
- **Lexer**: decoupage en tokens (mots, quotes, operateurs).
- **Parser**: creation d'une liste de commandes avec leurs arguments et redirections.
- **Expansion**: remplacement des variables d'environnement dans les tokens.
- **Execution**: gestion des builtins, commandes externes, pipes et redirections.

**Builtins supportes**
- `echo`, `cd`, `pwd`, `export`, `unset`, `env`, `exit`.

**Redirections et heredoc**
- Les redirections sont appliquees avant l'execution de la commande.
- Le heredoc lit jusqu'au delimiteur, ecrit dans un fichier temporaire, puis est utilise comme entree.
- Les signaux sont geres pour permettre d'interrompre un heredoc proprement.

**Pipes**
- Pour plusieurs commandes, un tableau de pipes est cree.
- Chaque processus enfant du pipeline duplique ses FDs avec `dup2`.
- Le parent attend la fin des enfants et met a jour le code de retour.

**Signaux**
- En mode interactif, `SIGINT` met a jour le statut et affiche un prompt propre.
- `SIGQUIT` est ignore dans le shell principal.
- Les processus enfants ont leurs propres handlers pour se comporter comme un vrai shell.

**Utilisation**
- Compiler: `make`
- Lancer: `./minishell`

**Resultat attendu**
- Un shell stable, capable d'executer des commandes simples et des pipelines.
- Une gestion correcte des erreurs et des codes de retour.
- Un comportement proche de bash pour les cas couverts.

**Apprentissages**
- Parsing complet d'une ligne de commande.
- Gestion des processus (fork, exec, wait).
- Redirections, pipes et heredoc.
- Signaux et comportement interactif.
