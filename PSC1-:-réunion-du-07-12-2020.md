## STUDIO

* Peu de travail actuellement sur MViewer Studio au niveau de la Région Bretagne et de Benjamin Chartier. L'écart entre le périmètre fonctionnel de MViewer et MViewer Studio se creuse.
* Connecteur store de thématiques : développement existant réalisé lors d'un codesprint (bouton "importer" de l'interface de création d'une thématique) sous la forme d'un POC. Nécessite d'être "industrialisé" au niveau du fonctionnement et de l'ergonomie. Information technique fournie par Sébastien : possible d'utiliser cette fonction de manière distante à condition que CORS soit activé côté serveur et que les chemins soient renseignés de manière absolue dans les configs des cartes.
* Présentation par Stéphane des schémas élaborés lors d'un codesprint pour revoir l'ergonomie du Studio :
  * [https://geobretagne.fr/explorer/public/2a6ace](https://geobretagne.fr/explorer/public/2a6ace)
  * [https://geobretagne.fr/explorer/public/819f57](https://geobretagne.fr/explorer/public/819f57)
* Générateur de template (intégration à terme de templates inspirés du travail d'Agathe sur Mviewer Template) ?
* Feuille de route -> initialisation d'un projet dans Github pour lister les évolutions envisagées (par Gaëtan). À compléter par les autres membres du PSC. La Région Bretagne se pose la question du développement interne ou du financement de développements externes pour certaines évolutions.

## MVIEWER - Organisation des contributions
* Comment favoriser les contributions à la documentation ?
* Mise à disposition du Mviewer Template pour la communauté. Réalisé dans le cadre d'une prestation avec la DREAL, le mviewer Template est un visualiseur proposant différents modèles de templates pré-configurés pour faciliter l'accès et l'usage des templates .MST + ressources associées (tutoriels et fiches de conception)  // Lien >> [https://geobretagne.fr/mviewer/?config=/apps/tutoriel/templates/config\_template.xml#](https://geobretagne.fr/mviewer/?config=/apps/tutoriel/templates/config\_template.xml#)

 --> pub dans la doc + PR github mviewer. 

   * Mviewer : les plugins en cours de développement - publicité ?
   * Mviewer : rythme des releases


## MVIEWER - Technique
* Fichier de conf et personnalisation
* répertoire démo/templates/apps/data : ménage à faire

## COMMUNICATION
* Communication : site, compte twitter ?

## Actualités
- mviewers 
  + RM
  + template : [https://geobretagne.fr/mviewer/?config=/apps/tutoriel/templates/config\_template.xml#](https://geobretagne.fr/mviewer/?config=/apps/tutoriel/templates/config\_template.xml#)
    + Sols de Bretagne : [http://geowww.agrocampus-ouest.fr/mviewer/#solsdebretagne](http://geowww.agrocampus-ouest.fr/mviewer/#solsdebretagne)

- mviewerStudio  
   * Store de dataviz (Fichier json) listant les thématiques.
   * Terminer le développement de la fonctionnalité.
   * Respecter  process de diffusion des applications (URL absolues, Headerss CORS...)
   * Qu'est devenu la demande de générateur de Template - Haute-Loire ?

## A faire

* Contacter Camp2camp sur le générateur de template / Benjamin ?
* Publicité des évolutions envisagées 
* Présenter lors du PSC les dernières évolutions
* Feuille de route : [https://github.com/geobretagne/mviewer/wiki/Feuille-de-route](https://github.com/geobretagne/mviewer/wiki/Feuille-de-route)
* Ajouter les membres du PSC sur site mviewer
* Partager la maintenance du Site (code source à partager) : développé sur Hugo ([https://github.com/smevel/mviewer-site)](https://github.com/smevel/mviewer-site)) et ([https://github.com/smevel/smevel.github.io](https://github.com/smevel/smevel.github.io) pour publication sur netlify
* compte gmail ?
* Compte twitter mviewer
* documentation mviewerstudio : sur github, dossier avec fichier en markdown
      --> rythme de réunion PSC  1 mois comme rythme release : lundi 14h
