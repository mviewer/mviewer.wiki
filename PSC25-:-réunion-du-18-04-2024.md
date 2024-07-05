# Mviewer : Maintenance & amélioration continue

## Migration vers Bootstrap 5 
* Initié lors du codesprint geOrchestra en mars 
* Priorisé avant la refactorisation du code
* En cours de test - éléments traités : 
  * Intégration de la lib 5
  * Migration de la lib de jquery vers la 3 
  * Ajout de la lib remix-icon car plus de glyphicons
  * Interface initiale (navbar / menu des thématiques / boutons d'action sur la carte / crédit)
  * Bloc des couches (légende et options) 
  * fenêtre d'interrogation bottom et right (mode par défaut)
  * Paramétrage des css par défaut (alizarin,..) avec uniqument les paramètres comme la couleur
* RAF en mode initial : 
  * toutes les modales, 
  * mode s et xs, 
  * affichage mobile
  * gestion des différents modes pour l'interrogation
  * fonctionnalités avancées (couches protégées ...)
  * plugins
* Retour d'expérience et démo

* Création d'un tableau partagé cahier de recette : https://lite.framacalc.org/bootstrapp-mviewer-a790
* Agathe créer la structure de base
* Jérôme et le PSC complète d'ici fin d'été

**=> Création d'une branche dédiée dans mviewer **

* Impacts sur l'existant ?
  * Peu d'impact sur les thèmes proches de l'original (ex : Région Bretagne)
  * Gros impact pour les thèmes personnalisés (ex : services Mégalis)
  * Plugins non officiels

**Objectifs d'annoncer une V4 en novembre**

* Opportunité de mettre à jour d'autres librairies et de les compresser

## Travail sur la séparation des démos
* Proposition d'organisation : https://github.com/mviewer/mviewer/issues/828
* Bonne pratique : lien symbolique vers /apps/demo
* Addons à déplacer dans /apps/addons (+ bonnes pratiques)
* Revue des démos à prévoir : tableau des démos (à garder / à supprimer / à ajouter)
* https://lite.framacalc.org/demo-mviewer-a7kz
* Cible : V4 (impact grand sur addon)

## Prochaine release 3.11
* QR code : API Google qui n'existe plus. Ajout librairie ou branchement sur un autre serveur

# Mviewer : évolutions

## Storymap
* Code : https://github.com/region-bretagne/storymap
* Intégration du projet StoryMap au sein de l'organisation Mviewer pour améliorer la visibilité du projet ?
* JDev mettra à jour prochainement les librairies mobilisées dans le code (openlayers, bootstrap) dans le cadre d'un projet avec Hervé Squividant
* Ok pour intégration dans l'organisation mviewer

## Interopérabilité
* Similitudes et différences Geoserver/QGisServer/Mapserver pour un usage avec mViewer
* Création d'un tableau
* Travail de Cédric sur GetMap (filtre) et légende

## Mviewer paramétrable
* Travaux avec Mégalis sur un mviewer paramétrable : https://geobretagne.fr/mviewer/?config=/apps/ma_commune/config.xml&commune=35115
* Utilisation d'API en sources de données
* Code : https://github.com/megalis-bretagne/mviewer-apps/tree/main/ma_commune

## Mviewer day 2024
* Préparation charte : modification par PSC
* Préparation formulaire inscription 
* questionnaire issues / évolution
* proposition cas d'usages
* Préparation comm avant l'été
