## Carnet Rose
 Naissance du premier bébé mviewer

## Gouvernance
Intégration de nouveaux membres au sein du PSC (Discussion #564) : cas de Jérôme Boutet (Idéo-BFC)
* Liens avec mviewer :
  * Marché de 5 ans avec Neogéo avec solution mviewer + mviewerstudio
  * Présentation PNR Morvan journée afigéo : dataviz mviewer 
  * Formation template mustache avec jdev (5 users)
* Envies :
  * S'impliquer et faire des dev fonctionnels (ex : impression)
  * Etre au courant de la roadmap + usages non GeoServer (~ mapserver / qgis server)
* Intégration validée par le PSC :
  * Intérêt d'avoir une autre structure non bretonne fonctionnant avec des services différents (mapserver, QGIS server)
  * Volonté d'implication dans la communauté

## Mviewer
### Réalisé :
* automatisation de la mise à jour de la doc Readthedoc grâce aux webhooks github

### Reste à faire :
* V4 avec Bootstrap 5 et sans Jquery : comment procéder (branche feature-561, nouveau dépôt) ?
  * D'abord le cœur, puis les addons (mise à jour des démo ?)
  * Vérifier compatibilité vieux navigateurs
* Documentation CORS : travail initié ici : https://mensuel.framapad.org/p/mviewer_cors-9sm7?lang=fr
  * A compléter avant intégration dans la doc

### Divers :
* Dev sur stats par Fabrice Phung (GéoBretagne) => intégration dans git à venir. Exemple restitution : https://geobretagne.fr/app/stats/getRRStats?app=France+Relance+en+Bretagne
* Echange sur "le projet", présentation satisfaisante : https://github.com/geobretagne/mviewer/projects/8

### Mviewer days
* Calendrier et actions à prévoir : rétro-planning
* mars : finalisation d'évaluation du nombre de participants + réservation lieu
lieu pressenti : lieu de la transformation publique (https://www.modernisation.gouv.fr/diffuser-linnovation-publique/le-lieu-de-la-transformation-publique)
* issue à faire pour informer les utilisateurs qui suivent Mviewer via gihtub
* sollicitation des autres plateformes : combien de personnes, quel programme
* avril/mai : communication sur événement
* septembre/octobre : événement
* Prévoir financement repas ?
* Faire une issue (définition des sujets en collaboration)

## Mviewer studio
### Réalisé :
* Resynchro  develop / master
* Correction des actions github pour la production d'images Docker (https://hub.docker.com/repository/docker/mviewer/mviewerstudio)

### Reste à faire :
* Récupération du travail d'Hannah sur l'interface graphique (PR #110) sur develop à faire

### Divers
* Synchro mviewer studio avec la version de néogéo : https://github.com/neogeo-technologies/idgo-mviewerstudio-proxy