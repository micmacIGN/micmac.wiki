# Pour contribuer au projet MicMac il est recommandé de suivre la procédure ci-dessous:

1. Créer une "issue" ou ajouter un commentaire sur une "issue" existante pour signaler votre intention d'effectuer des modifications dans le code source de MicMac.
2. Créer une branche dédiée aux développements concernant cette "issue":
Pour les développeurs disposant des droits suffisants cela peur être fait en créant une branche dans le dépôt https://github.com/micmacIGN/micmac.git
Pour les autres: il est recommandé de faire un fork dans leurs dépôt gitHub (ex: https://github.com/gmaillet/micmac.git)
3. Pendant la phase de développement il est recommandé de régulièrement synchroniser sa branche avec la branche master du dépôt officiel (https://github.com/micmacIGN/micmac.git)
4. Si le développement est long ou complexe, il est recommandé d'informer régulièrement de l'avancement des travaux en ajoutant des commentaires dans la "issue" correspondante. On peut demander aux autres développeurs de valider des choix techniques en cours de développement ce qui facilitera le travail de review et d'intégration des développements
5. Lorsque le développement est terminé, il faut le proposer comme un "Pull Request" afin qu'il puisse être intégré au master du dépôt officiel (il préférable de nettoyer l'historique avec une commande `git rebase -i` avant de soumettre la pull request pour avoir un nombre minimal de commits et pour ne pas mélanger les développements avec les merges du master)

# Les commandes GIT à utiliser
## Pour créer une branche
`git checkout -b nom_branche`

Cette branche n'est créée que dans l'historique local du dépôt. Pour la pousser vers le serveur il faut faire:
`git push origin nom_branche`

Pour changer de branche: `git checkout nom_branche`

Pour lister les branches présentent dans l'historique local: `git branch`

Pour lister toutes les branches (y compris celles du serveur): `git branch -a`


## Pour créer un commit (c'est-à-dire mettre des modifications dans l'historique local du dépôt)
`git commit -am "My feature is ready"`

Cette commande va mettre dans le commit toutes les modifications en cours sur des fichiers déjà versionnés. Si on souhaite choisir les modifications à mettre dans le commit il faut procéder en deux étapes:
* D'abord on choisit les fichiers à pousser dans le prochain commit: `git add liste_de_fichier`

* Puis, lorsque tous les fichiers ont été sélectionnés avec une ou plusieurs commandes add, on peut créer le commit: `git commit -m "Mon commentaire"`

## Pour se synchroniser avec un ou plusieurs serveurs distants
Git conserve la trace du dépôt distant cloné, il est appelé "origin", on peut vérifier à tout moment la liste des dépôts distants avec la commande:

`git remote -v`

Lorsque l'on crée un fork (par exemple, si on ne dispose pas des autorisations pour créer une branche sur le dépôt officiel), le dépôt "origin" correspond au fork, mais on a intérêt a ajouter aussi la référence du dépôt officiel pour récupérer régulièrement les évolutions de ce dépôt. Il faut utiliser la commande:

`git remote add upstream https://github.com/gmaillet/micmac.git`

 Pour se synchroniser avec la branche master du dépôt à l'origine du clone:
`git pull origin master`

Pour se synchroniser avec le dépôt upstream:
`git pull upstream master`

Pour pousser les commits locaux d'une branch vers le serveur:

`git push origin nom_branche`






