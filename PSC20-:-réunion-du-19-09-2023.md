Ordre du jour PSC 19/09/2023
    
# Préparation webinaires
* Point inscriptions + solution webinaire
* actu sur site / twitter / matrix / linkedin

## Mviewerstudio 5/10 14h - 15h
Public :  pas ou peu de connaissances sur le mviewer studio

Déroulé : 
* Présentation du studio [Sébastien] (10min) :
Historique
Besoins initiaux
A quoi ça sert ?
* Contexte et présentation des projets de refonte / évolution  (10min = 5mins chacun) :
Loïc pour le projet de refonte (Région Bretagne)
Elodie Tessier pour le projet d'évolution (Mégalis Bretagne)
* Présentation des nouveautés [Sébastien] (10min) :
Refonte de l'IHM = réorganisation des fonctionnalités dans 4 sections + ajout d'un wizard + actualisation du style et des librairies (Bootstrap 5 et OL7 )
* Evolutions : publication des apps, sauvegarde des apps + versionnement, générateur de templates, ajout des nouvelles fonctionnalités mviewer, ajout des couches vector-TMS + fond de plan

    > Démo [Loïc] (15min)
    
    > Questions (15min)
    
    > Conclusion : Lien vers la Vidéo : https://mviewer.netlify.app/video/DesignMotion_Mstudio2023_UserCase_compress.mp4
     
    > Question intention de déploiement


Faire un temps d'échange entre chaque partie - questions à anticiper : installation, ...

-> Voir avec les personnes concernées pour préparer le support / timing / déroulé 

Réunion sur zoom / lien à partager aux participants la veille du webinaire

## Mviewer 12/10 14h - 15h30
Animation : Loïc

### Les nouveautés de 2023 (15 min)
PSC mviewer : releases depuis novembre 2022
Vincent Fabry : ajout de couches WMS, webcomponent datahub
Perspectives / feuille de route

### Cas d'utilisation :
* Où vivre (François Lavessière AlterMap)
* Suivi de projets gouvernementaux (Lionel Todome)
* Prototype of the Observatory for Gold and Security (Flavie Blard GEO212)
* ARS Bourgogne-Franche-Comté / IDéo BFC (Jérôme Boutet)

Durée : 10mins de présentation + 5mins questions
Maître du temps avec timing : Stéphane, Jérôme
Prise de question : Stéphane, Jérôme    

Présentation .pdf à fournir avant
Loïc gère le partage d'écran entre présentateurs

Gestion des questions : poser des questions sur le chat durant les présentations + prise de parole en fin de présentation 

## Charte mviewer 
https://annuel2.framapad.org/p/mviewer-charter-a2zj?lang=fr

## Technique
Modification des fonds de plans GéoBretagne qui sont KO ? 
- Ortho IGN par défaut
- OSM 
-> Modifier les liens dans les démo [RB]
Compatibilité ELS 7 => voir avec Pierre
Release ? Bug https://github.com/mviewer/mviewer/issues/762 à corriger

API (georisque, gpu, service public)
- Expérience Agrocampus sur les sols https://geosas.fr/solsdebretagne/#
montée de version :
openlayers 7.1 -> 8.1 (https://github.com/openlayers/openlayers/releases/tag/v8.1.0)
bootstrap / jquery

## Utilisateurs
- Kermap : https://www.nosvillesvertes.fr/assets/img/Expertise/services-ecosystemiques-nos-villes-vertes.jpg
- Ajout cartes de démo dans site web : Observatoire Parc naturel normandie maine
Une carte générale de notre territoire : https://observatoire.parc-naturel-normandie-maine.fr/cartes/generale
Une carte diachronique de 1950 à 2020 sur le bocage de notre territoire : https://observatoire.parc-naturel-normandie-maine.fr/cartes/bocage-diachronique
Une carte présentant les chiffres clés de l'évolution du bocage : https://observatoire.parc-naturel-normandie-maine.fr/cartes/evolution-bocage
Une carte des sites géologiques du Géoparc Normandie-Maine : https://observatoire.parc-naturel-normandie-maine.fr/cartes/geoparc

## Divers
- OSOR Awards 2023 : https://ec.europa.eu/eusurvey/runner/OSORawards2023 : doc en Anglais
- Questionnement sur la visibilité de mviewer aux geodatadays
- Prochaine réunion