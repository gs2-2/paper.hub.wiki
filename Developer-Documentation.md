# Developer Documentation

## Development Environment
* **Version Control:**
Git(Hub) is used for version control, using the [feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow).

* Please use the [airbnb code style](https://github.com/airbnb/javascript). Use
  * `'` for strings
  * hard tabs, not spaces for indentation
  * [JSdoc](https://en.wikipedia.org/wiki/JSDoc) to annotate every non-trivial function

* Dependencies are resolved with `npm` and `bower`.

## Working on the Project Server
Es ist möglich sich über SSH mit dem Server zu verbinden. Dazu muss man im Uni-Netz eingeloggt sein.
Auf Linux einfach folgendes ins Terminal hauen:

    ssh -l <DEINNUTZERNAME> giv-geosoft2c.uni-muenster.de

Auf Windows wird dafür ein Client (zB [PuTTY](http://www.putty.org/)) benötigt.

Ein Clone des paper.hub-Repositorys liegt unter `/opt/paper.hub/` (`cd /opt/paper.hub`).
Hier können die üblichen git commands verwendet werden:

* Aktuellste Version holen:    `git pull origin`
* Auf anderen Branch wechseln: `git checkout <BRANCHNAME>`


## External Ressources
* [Roadmap](https://trello.com/b/ccnekuKK/)
* Pflichtenheft