## mviewer
* Avez-vous vu ça : GoGoCartoJs : https://pixelhumain.github.io/GoGoCartoJs/ ?
* Sujet "dans l'air du temps" - GeoFrabrique, baserow, etc...

**Besoins de la Région Hauts-de-France**
* impression : https://github.com/geobretagne/mviewer/issues/467
* info-bulle sur couche WMS : https://github.com/geobretagne/mviewer/issues/503
* exemple d'une infobulle sur une couche MVT : https://kartenn.region-bretagne.fr/kartoviz/?config=demo/customlayer.xml
* doc sur les tooltips sur couches non WMS : https://mviewerdoc.readthedocs.io/fr/latest/doc_tech/config_layers.html?highlight=tooltip#parametres-pour-les-couches-non-wms
* aujourd'hui l'interrogation d'une couche WMS avec GetFeatureInfo est déjà réalisé dans le cadre du mode d'interaction par défaut (interrogation de la carte). Les infos récupérées sont envoyées et affichées dans le template des entités sélectionnés.
* Une manière de faire : considéré le tooltip comme une zone d'affichage du template au même titre que la panneau du bas et le panneau de droite. Du coup ce tooltip serait plutôt une pop-up.

## Revue Road map
* issue 508
* utiliser un paramètre (config.xml) searchPattern="value%" 
* Voir fonction makeCQL_Filter
* Mviewer days

## mviewer studio
* releases 3.2 et 3.3
* documentation de la compatibilité avec mviewer : quelles versions de mviewer fonctionnent avec quelle version de studio ?
* activation des discussions dans le projet Github
* bugs : recherche dans les catalogues GeoNetwork, HS ?
