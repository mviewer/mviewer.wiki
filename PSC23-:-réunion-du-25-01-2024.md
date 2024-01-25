Réunion du 25/01/2024

# Mviewer day 2024
* Choix date :  21 novembre 2024.
* Format : réunion PSC le lendemain
* Prérequis
  * Charte
  * Une ébauche proposée, en attente de reprise / amélioration
  * Evaluation financière des évolutions du cœur ?
  * Proposer des évolutions / maintenance à financer :
  * Questionnaire en amont ? Avec une priorisation
  * Evaluation financière
  * Charge
  * Intérêt pour la communauté

# Mviewer : Maintenance & amélioration continue
## Migration Bootstrap
* La migration vers la version 5 ne fonctionne pas actuellement => besoin de faire une POC
* Actualiser l'interface en mettant des variables. Impact sur les CSS personnalisés. Une variable pour changement de la couleur, la font dans le XML directement.
* Permet la non dépendance à jquery
* Gros changement : les modales, nouvelles classes et composants.
* Quelles actions ? Sous quels délais ?
## Refonte du style CSS
* Pourquoi ?
Quelles actions ?
* Sous quels délais ?
## Réduction du phénomène asynchrone
* Action : Remplacer Ajax / fetch par fonctions Await
* Quels délais ?
## Séparation démo / code source = déplacer les modules de /demo vers un répertoire /extensions => Quels impacts ?
* Déplacement des dossiers /demo, /data, /customcontrol, /customlayers, /templates dans un repository dédiée aux démos
* Mises des extensions dans un dossier /extensions
* Prévoir une com en début d'été et dans les issues
## Balises opengraph 
* Pourquoi faire ? Améliorer le partage de carte mviewer dans les réseaux sociaux
* Retours de tests d'@Agathe
* https://www.opengraph.xyz/url/https%3A%2F%2Fgis.jdev.fr%2Fmviewer%2F
* Limites et actions
* But : avoir un style générique mviewer avec une imagette personalisable

# Mviewer : Veille
* De nouveaux projets ? De nouveaux utilisateurs ? Des retours divers ?
  * Déploiement d'un mviewer pour syndicat de rivière
  * Présentation aux élus de la métropole de Dijon en mars
* Retour échange avec Someware sur stratégie de développement
  * Besoin en tant que prestataire d'avoir une roadmap : upgrade et changements majeurs
  * Besoin d'un visualiseur 3D : Mviewer 3D pour le jumeau numérique. Acquisition de données (mnt, texturage) puis restitution avec paramétrage simple (fichier config)
  * attentes : 
    * formats de données vectorielles : vector tiles, flat geobuf et raster : COG
    * refonte technologique : exemple du fichier de configuration (json / xml)

# Mviewer : sujets divers
* geOrchestra : codesprint de mars en Ariège & geocom à Lille
* Quels événement open source ?
* Rubrique trucs et astuces https://github.com/mviewer/mviewer/discussions/categories/trucs-et-astuces


# TODO pour le prochain PSC :
* Lister les évolutions prioritaires via les issues (chacun 5 issues) de mviewer et studio
* Loïc : contact Maud pour le 21 novembre
* jerome : un brief commercial de quelques lignes (à réfléchir)

