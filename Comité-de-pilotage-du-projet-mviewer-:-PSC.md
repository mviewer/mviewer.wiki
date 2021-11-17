Le PSC est le comité de pilotage du projet mviewer qui se réunit régulièrement pour évoquer les futurs projets du mviewer et mviewerstudio.
Vous trouverez ci-dessous les comptes rendus de ces différents points.

## Voici la composition du PSC

**Région Bretagne**

Loïc Ecault

Stéphane Mevel-Viannay

Sébastien Pelhate

**JDEV**

Agathe Adam

Gaëtan Bruel

**Indépendant**

Benjamin Chartier

## PSC8 17/11/2021

**Doc**
* La doc ne build plus ==> Vérifier la doc Sphinx en local
* Question sur l'accès au build => Un seul compte existant via une adresse générique géobretagne.
* Voir si on peut utiliser une action GitHub + Sphinx

**Backport des issues**
* Pas de backport, on fait une release type vX.y

**Mviewer template**
* Mettre  à jour les PDF (si conservés), corriger les fautes, revoir le JS des exemples, etc.
* Pour la prochaine release

**Road Map**
* Bugs (à prioriser)
* Update Mviewer template
* Voir pour ajouter les customcontrols ou custom layer ou opacité (etc) dans un bloc secondaire ou principal de la légende. Le bloc principal étant la légende (forme, symbologie). Le bloc secondaire étant actuellement l'opacité, analyses, custom controls, etc... ==> Créer une issue.
* Voir pour rendre masquable l'opacité / infos de la source / d'autres controls standards (peut-être dans une zone masquée pour reprendre le comportement décrit dans le point précédent).
* Rendre modifiable le titre "Analyse"  ==> Créer une issue.

**Lien vers la feuille de route** >> Vers projet GitHub

**Stats par application**
* Avoir des métriques par carte
* Roadmap 2022 ?
* Analyse des stats depuis les logs Apache
* Il existe un paramètre caché dans Mviewer qui lance un service pour sauvegarder IP, heure, appli
* Voir dans un config.xml ==> stats="true" statsurl="../ws/kartenn/log.php"/>
* Permet d'appeler un service web et envoyer 3 paramètres à chaque appel du XML
* A documenter ?
* Google Analytics ? Matomo ? (balise dans le Header)
* Un retour possible en 2022 selon travaux de chacun
* Générateur de styles vecteur et de templates >> outils utiles

**Communication PSC**
* Création d'une page sur le Wiki
* Y insérer les CR des PSC
* Communiquer sur le PSC et la gouvernance

**Edition dans Mviewer** 
* Geocontrib  >> Pas d'API
* Directus / Baserow (avec API ?) ==> Retrouver la VIDEO Open source Exp.

**Site Mviewer**
* Achat nom de domaine Mviewer ==> Voir les prix / contributions
* Proposition d'un blog (page avec des articles, actualités...) ==> A voir
* Pourquoi pas réutiliser les github pages ? https://github.com/smevel/smevel.github.io

**Catalogue des démos**
* On peut utiliser github pages
* Rajouter une démo templates et index
* Revoir les tags ==> Faire issue avec fonctionnalités à définir

**Formation**
* JDEV : https://jdev.fr/resources_pages/formations/f_mviewer.html

**Mviewer days**
* Si Maison de la Bretagne Paris > 40 assis, 85 debouts > A confirmer
* Sinon voir les grands utilisateurs

**_Prochain PSC 12/01_**