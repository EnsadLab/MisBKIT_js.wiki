## Commandes de bases

Pour avoir un aperçu de l'étât du répertoire. Liste la branche sur laquelle on est, les fichiers non "addés", non "commités" et etc..:
> git status  
``` console.log("coucou"){  
> console.log("s");  
> };```

Pour switcher sur une "branch":
> git checkout branch_name (ex: git checkout develop-alex)

Pour rajouter un fichier qui n'est pas encore "tracké":
> git add filename

Pour adder tous les fichiers modifiés et les commités:
> git commit -a -m "mon commentaire"

Pour mettre à jour notre répertoire avec le répertoire remote :
> git pull

OU lorsqu'on est sur une branch

> git pull origin branch_name (ex: git pull origin develop-alex)

Pour "pusher" nos modifications sur le répertoire remote:
> git push

OU lorsqu'on est sur une branch

> git push origin branch_name (ex: git push origin develop-alex)

## branches

Pour créer une nouvelle "branch":
> git checkout -d branch_name

Pour "pusher" notre nouvelle "branch":
> git push origin branch_name

## cleaning

Si par mégarde on se retrouve avec pas mal de fichiers non trackés que l'on aimerait supprimer, la commande git clean peut être super pratique.

Liste les fichiers non trackés:
> git clean -n

Pour supprimer tous les fichiers et répertoires non trackés:
> git clean -fd 

## working with branches

Merge your branch with another one:

> add, commit, pull, push on your branch (git pull origin develop, git push origin develop "for example")

> git checkout develop-cec (go to the other branch you want to merge)

> git pull origin develop-cec (fetch the changes that have been done in that branch)

> go back to your branch: git checkout develop

> merge with the other branch: git merge develop-cec

> don't forget to push again the changes: add,commit, pull, push on your branch (git pull origin develop, git push origin develop "for example")

