## Mviewer studio
### Finalisation merge develop vers master
* Problème test unitaire github action pour générer une image docker
* Procédure install incomplète docker
* Release à faire (draft) sur master hors problème docker
* Une fois fait, ajout du travail d'Hannah sur l'interface graphique (PR #110) sur develop.
* Complexe car travail d'Hannah partant de la branche master
### Simplification IHM mviewer studio
* La région a demandé un chiffrage à jdev sur l'évolutions à fonctionnalités constantes
* https://github.com/geobretagne/mviewerstudio/issues/101

## Roadmap
Une organisation plus claire semble intéressante. Le but est d'avoir une vision des évolutions / bugs en cours et une priorisation. Ce tableau sera abordé à chaque PSC.

**Issue en évolution / bug :**
* Next release
* Important
* Secondaire
* Abandonné

**=> Loïc y réfléchit et propose un projet.**


## Readthedoc MVIEWER
=> comptes permettant d'accéder à l'administration readthedoc du projet (https://readthedocs.org/projects/mviewerdoc/)
* Ajout d'autres compte comme admin / mainteneurs de la doc
* Voir comment automatiser la mise à jour de la doc depuis github => menu intégrations dans readthedoc (section webhools dans GitHub  - settings > webhooks)

## REX STATS GéoBretagne
* Mise en place d'un dev python pour suivre les stats d'utilisation des mviewer en se basant sur les logs Apache ou nginx.
* Question respect RGPD : utilisation des IP dans les stats
* Plus largement, comment intégrer des cas d'usages type #165 : https://github.com/geobretagne/mviewer/issues/165.

**Proposition: test dans la partie discussions https://github.com/geobretagne/mviewer/discussions**

## Nouvelles issues à traiter
* Voir pour ajouter les customcontrols ou custom layer ou opacité (etc) dans un bloc secondaire ou principal de la légende. Le bloc principal étant la légende (forme, symbologie). Le bloc secondaire étant actuellement l'opacité, analyses, custom controls, etc... ==> Créer une issue. (GB)
* Voir pour rendre masquable l'opacité / infos de la source / d'autres controls standards (peut-être dans une zone masquée pour reprendre le comportement décrit dans le point précédent).

## Site Mviewer
* Pourquoi pas réutiliser les github pages ? (au retour AA)
* Intégration de la page démo + modifications
  * Rajouter une démo templates et index
  * Revoir les tags ==> Faire issue avec fonctionnalités à définir

## Long term release
Evolution techno de mviewer : chiffrage à venir

* Migration vers boostrap 5
* CSS
* JQuery
* Librairie OpenLayers

## Divers
* FAQ #93 : https://github.com/geobretagne/mviewer/issues/93  => ajoute dans discussions ?
* https://github.com/geobretagne/mviewer/issues/190 : problème d'utilisation de flux http (exemple GeoIDE) si mviewer servi en https. 
  * Solution actuelle : utilisation du proxy GéOrchestra