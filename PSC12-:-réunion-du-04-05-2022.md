## Présentation geOcom 

Mardi 17 mai 16h30 Durée : 30min

**Mviewer : Un visualiseur léger, polyvalent et agnostique qui s’intègre facilement à geOrchestra : nouveautés, feuille de route, cas d’usages.**

PLAN
* Intro courte présentation mviewer -> Agnostique
* Vie du projet
* Salon matrix
* une activité continue (présentation PSC, nombre de commits, des évolutions phares) 
* Fonctionnement Mviewer et georchestra (OBLIGATOIRE !)
* Evenements : mviewerday / geodatadays
* Feuille de route
  * améliorations mviewer/mviewerstudio
  * modernisation et refactorisation du code
  * Un travail sur le style avec une designer de choc !
* Démos / cas d'usages
  * Tour Eiffel : https://santegraphie.fr/mviewer/?config=apps/dame_de_fer.xml#
  * Page embarqué : https://www.bretagne.bzh/actions/grands-projets/fibre-pour-tous/deploiement/
  * LabAcces : http://vulnerabilite.prs.csm.ovh/?config=apps/vulnerabilite/fsn.xml#
  * Mégalis : https://geobretagne.fr/mviewer/?config=/apps/megalis-services/config.xml
  * France Relance : https://cms.geobretagne.fr/content/france-relance-en-bretagne

## Points issues
* Cohérence develop / master - A voir par GB / SP lors de la prochaine release + compléter doc (voir hotfix)
* Remplacer Jquery par vanilla JS #561 - En cours, pas fini pour tout de suite
* Chargement des components ASYNC - Amélioration à trouver (ex: promisesAll)


## Divers
* Liaison mviewer / mreport
* Isochrone : nouvelle API IGN = https://geoservices.ign.fr/services-web-experts-calcul. Plugin à mettre à jour
* Tests IGN (https://kartenn.region-bretagne.fr/kartoviz/?config=apps/region/tmp/ign.xml#) à intégrer dans démos
* Cahier des charges interface utilisateur mviewerstudio (Région Bretagne)
* Cahier des charges en cours sur industrialisation mviewer/mviewerstudio (Megalis)