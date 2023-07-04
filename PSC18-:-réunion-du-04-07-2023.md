# Organisation webinaire communauté mviewer + studio (Octobre)

## Organisation PSC
* Caler 2 dates en octobre (mardi ou jeudi)
* Formulaire d'inscription au(x) webinaire(s)
* Durée :  2 x 1 heure (mviewer + mviewerstudio)
* Mettre en place un salon zoom / outil Etat
* Envisager un enregistrement du webinaire pour mise à disposition de la vidéo 
### Communication : 
* salon matrix
* mail aux anciens participants
* geotribu
* site
* twitter

## Webinaire mviewerstudio 1h
* Démo + échanges

## Webinaire mviewer 1h

### Nouveautés mviewer
* PSC : présentation des nouveautés (Sensor, TMS)
* Geo2France Vincent Fabry
  * plugin ajout de couches
  * morceau de datahub webcomponent

### Cas d'usages

**Altermap https://ou-vivre.fr/**
* https://app.ou-vivre.fr/map/?config=apps/explore.xml#

**Geo212 Flavie Blard : l’application POGS **
* L’application POGS (Prototype of the Observatory for Gold and Security) :  dans le cadre du développement d'un observatoire collaboratif, l’application POGS aborde les éventuelles interactions entre l’activité minière et les actes violents au Sahel pour le compte de l'Autorité du Liptako-Gourma. En pièce jointe vous trouverez une présentation succincte des analyses offertes par l’application.

### COVAGE Lionel TODOME
* Un cas d'usage de mviewer pour le suivi de projets gouvernementaux et d'indicateurs sociaux. Je ne suis pas certain de le mettre en prod l'année prochaine, mais serait-ce possible de présenter une version démo ?
* Vidéo de présentation : https://drive.google.com/file/d/1ZkOgWpakFxRZfm0REyH6wwzz1ZAzieW8/view
* Fait sur temps personnel et destinée au grand public

* Action Agathe : demander à Picardie Nature si il souhaite présenter l'application Obépine (https://arthropoda.clicnat.fr/mviewer/?config=apps/obepine.xml#) Attention données de test | à ne pas diffuser pour le moment

# Charte mviewer
* Premières ébauche de règles de communauté : https://semestriel.framapad.org/p/charte_mviewer_projet-a0di?lang=fr
* Travail à reprendre cet été

# Mviewerstudio
* Release version 4 à terminer : manque juste la PR avec les logos ? + code style (black pour python et prettier pour JS / JSON via prettier online).
* Questionement accès catalogue distants type GN4

# Site
* Ajout de la video pour mviewerstudio produite et présentée par Agathe lors du geOcom (geOrchestra)
* passage sur un site jekyll sur github pages ?
  * template dizer-jekyll : https://github.com/themefisher/dizer-jekyll
  * test : https://smevel.github.io/dizer-jekyll/

# Mviewer
* Questionnement sur l'intégration de données WMTS (IGN enR https://geoservices.ign.fr/portail-cartographique-enr et flux https://geoservices.ign.fr/services-web-experts-energies-renouvelables) : custom layer ou PR ?
* composant mviewer instanciable dans des applications : "mviewer mapcontrol"
* cas d'usage
* PR Rennes métropole à valider