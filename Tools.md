- Glances http://glances.readthedocs.org/en/latest/glances-doc.html#csv
- https://influxdb.com/
- http://grafana.org/
- https://blog.raintank.io/democratize-metrics-sounds-interesting-but-what-does-it-mean/

## GNU/Linux

* [[Final Term|http://fedoramagazine.org/final-term-a-new-terminal-emulator-in-development/]]
* [[ttysnoop|http://linux.die.net/man/8/ttysnoop]]

## Visualización

* [[Gource|https://github.com/acaudwell/Gource]]

## Navegadores

* Opción 'Inspect element' en el menu contextual que incorporan algunos navegadores
*  Addons para Firefox
  * [[Rainbow Color Tools|https://addons.mozilla.org/firefox/addon/rainbow-color-tools/]]
  * [[ChatZilla|https://addons.mozilla.org/firefox/addon/chatzilla/]]
  * [[WebRank SEO Toolbar|https://addons.mozilla.org/firefox/addon/webrank-seo-toolbar/]]
  * [[Tile Tabs|https://addons.mozilla.org/eu/firefox/addon/tile-tabs/]]

## git workflow: how to contribute

* [[GitHub glossary|https://help.github.com/articles/github-glossary/]]
* [[Good resources for learning git and GitHub|https://help.github.com/articles/good-resources-for-learning-git-and-github/]]
* [[GitHub Guides|https://guides.github.com/]]
* [[Pro Git, Distributed Workflows|http://git-scm.com/book/en/v2/Distributed-Git-Distributed-Workflows]]
* [[Atlassian, comparing workflows|https://www.atlassian.com/git/tutorials/comparing-workflows]]

Puesto que por el momento el grupo de trabajo es pequeño, se sigue un [[workflow centralizado|http://git-scm.com/book/en/v2/Distributed-Git-Distributed-Workflows]]. En el capítulo 5 de [[Pro Git|https://progit2.s3.amazonaws.com/en/2014-11-09-19024/progit-en.111.pdf]] se pueden consultar las diferentes situaciones que pueden darse al [[contribuir en un projecto|http://git-scm.com/book/en/v2/Distributed-Git-Contributing-to-a-Project]]. En el capítulo 6, se ofrece información muy detallada sobre [[cómo configurar GitHub|http://git-scm.com/book/en/v2/GitHub-Account-Setup-and-Configuration]] y [[cómo contribuir en un proyectos en GitHub|http://git-scm.com/book/en/v2/GitHub-Contributing-to-a-Project]]. Este último aspecto es la versión extendida de [[Fork a repo|https://help.github.com/articles/fork-a-repo/]], y se centra en contribuir en un proyecto del que no somos colaboradores, por lo que no es de aplicación para el workflow seguido dentro de los GEAs, pero sí puede ser de interés para colaboraciones puntuales con otros GEAs a los que no pertenezcamos.

## Bibliografia
  * [[CSS tutorial|http://librosweb.es/css/]]

## git cheat sheet

  * [[Github git cheat sheet|https://training.github.com/kit/downloads/github-git-cheat-sheet.pdf]]
  * [[Git-Tower git cheat sheet|http://www.git-tower.com/blog/git-cheat-sheet-detail/]]

***
    $ git clone [url]                #Downloads a project and its entire version history
    $ git status                     #Lists all new or modified files to be committed
    $ git add [file]                 #Snapshots the file in preparation for versioning
    $ git reset [file]               #Unstages the file, but preserve its contents
    $ git diff                       #Shows file differences not yet staged
    $ git diff --staged              #Shows file differences between staging and the last file version
    $ git commit -m "[message]"      #Records file snapshots permanently in version history
    $ git commit -a -m "[message]"   #Snapshots all the modified files and records permanently in version history
    $ git branch                     #Lists all local branches in the current repository
    $ git branch -a                  #Lists all remote branches in the current repository
    $ git branch [branch-name]       #Creates a new branch
    $ git checkout [branch-name]     #Switches to the specified branch and updates the working directory
    $ git merge [branch]             #Combines the specified branch’s history into the current branch
    $ git branch -d [branch-name]    #Deletes the specified branch
    $ git rm [file]                  #Deletes the file from the working directory and stages the deletion
    $ git rm --cached [file]         #Removes the file from version control but preserves the file locally
    $ git mv [original] [renamed]    #Changes the file name and prepares it for commit
    $ git log                        #Lists version history for the current branch
    $ git log --follow [file]        #Lists version history for a file, including renames
    $ git diff [1branch]...[2branch] #Shows content differences between two branches
    $ git show [commit]              #Outputs metadata and content changes of the specified commit
    $ git remote add [bookmark] [url]  #Add new remote repository named bookmark
    $ git fetch [bookmark]           #Downloads all history from the repository bookmark
    $ git merge [bookmark]/[branch]  #Combines bookmark’s branch into current local branch
    $ git push [alias] [branch]      #Uploads all local branch commits to GitHub
    $ git pull                       #Downloads bookmark history and incorporates changes

A text file named `.gitignore` [[suppresses|https://help.github.com/articles/ignoring-files/]] accidental versioning of files and paths matching the specified patterns, for example:

    *.log
    build/
    temp-*