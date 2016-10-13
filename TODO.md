# README

Ajouter un README pour les utilisateurs et administrateurs de site Omeka : comment installer ? Comment utiliser ? Un exemple clair et complet.

Dans l’état de développement, ce README est encore prématuré, parce qu’il deviendrait contractuel. Mais, une telle doc vaut la peine d’être écrite sur le wiki, elle deviendrai programmatique, disant ce que le logiciel doit faire (et en fonction de quoi il y a un bug).

* détailler les entrées/sorties, les options du plugin, le format du fichier csv attendu...
* supprimer l'option de débogage ?
* clarifier les textes de l'option des formats de fichiers
    ** "Formats de fichiers téléchargeables" : explications pas super claire, notamment dans « Pour que les anciens items suivent une modification de la politique, il faut regénérer tous les formats d’export (cf. ci-dessus). » à quoi le "ci-dessus" fait-il référence ?
* clarifier les options avancées (et notamment leur donner des noms explicites pour pouvoir... les nommer)
    ** "dossier de travail" : pas testé, pas nécessaire sur mon installation. Dans quel cas cela peut-il l'être ? À quoi cela sert-il ? — Pb rencontré dans une install,  Quand un serveur a des limites sur le disque WWW, ou bien si 
* Ne pas conseiller de cocher "Disable File Upload Validation" dans les settings ($PATH/omeka/admin/settings/edit-security) mais plutôt conseiller ajouter "xml" dans "Allowed File Extensions" et "application/xml" dans "Allowed File Types"

# Imports

* kesako exactement ? Pourquoi pas CSVImport ?
* prévoir un warning, une demande de confirmation et/ou un rapport d'import car certaines méta-données peuvent être écrasées par l'import
* faut-il prévoir à l'import de laisser le choix : dans le cas de données concurrentes, 1) conserver les données déjà définies dans le contenu, 2) écraser les données, 3) effacer toutes les données du contenu avant l'import [dans ce cas, même les contenus non concurents seront effacés], 4) concatener les données [cas qui revient à démultiplier les données concurrentes]


# Options

* possibilité de personnaliser : icône ou type de lien pour récupérer les différents formats
* possibilité de personnaliser en ajoutant ses propres icônes dans son thème
* Préciser quelque part la création des deux types de contenus définis par le plugin : "Article" et "Lettre" en spécifiant ce que cela implique.


# Affichage

* quand le plugin est actif, tous les contenus sont affichés à travers les views du plugin. Or certains sites Omeka contiennet des contenus de différents types ou bien à différent état d'avancement ainsi il pourrait être utile de prévoir des affichages alternatifs et laisser le choix d'utiliser ou pas la vue "Bookmeke"
    ** soit par collection, soit par contenu, soit "automatique" (si un fichier TEI est présent, utiliser l'affichage "TEI"), soit la possibilité de personnaliser tout cela
    ** Par exemple, je choisi par une option du plugin d'utiliser la vue "Bookmeka" pour a) tous les contenus, b) tous les contenus ayant un fichier xml/tei associé, c) aucun contenu ET je peux spécifier au sein d'une collection si pour les contenus de celle-ci j'utilise la vue Bookmeka pour a), b) ou c) ET je peux aussi re-définir ceci au niveau d'un contenu. Ainsi un contenu peut ne pas s'afficher en Bookmeka même si j'ai choisi l'option du plugin a) et l'option de collection a) parce que le contenu en question à l'option c).
    ** En gros, je vote pour une flexibilité maximum.
    ** Sachant qu'il faut permettre à chaque fois d'éventuellement re-écrire (ou pas) les options plus spécifiques quand je définies une option à périmètre moins spécifique
    ** Par exemple, mon contenu 1 a l'option a) et je modifie l'option Collection de a) vers c) : est-ce que cela se répercute sur tous les contenus et mets à jour les options Contenus ? Ou pas ?)

* le résultat est pas mal : affichage du sommaire, visualisation par "chapitre", etc.
* mais, comme d'habitude avec Omeka, le visuel est assez moche. Ça s'intègre d'ailleurs plus ou moins bien selon le thème (mais plutôt moins que plus...).
* il faut à mon avis : offrir différentes possiblités d'affichage (en définissant des options dédiées de plugins ou de thème), tester l'intégration sur différents thèmes et tenter d'avoir un résultat suffisament générique pour que ça donne quelque chose de pas trop mal en général. Passer par des hooks
* on perd l'accès au nom de la méta-donnée qui au contraire est plutôt mis en avant sur Omeka, est-ce bien ou pas ? Je me pose la question.

# Formats, flux, transformations…

* Si c'est un odt : n'est pas conservé
* Si c'est un TEI, il est lui-même utilisé comme format pivot et ré-exportable tel quel (ou bien subit-il une transformation ?)
* Et si c'est un TEI mais que l'export TEI n'a pas été sélectionné dans les options du plugin, que se passe-t-il pour ce fichier ?

# Environnement

* Comment tout cela s'articule-t-il avec Nakalona ? Quel fichier y est stocké (xml/tei uniquement, tous) ?
* D'ailleurs de façon plus large (mais là c'est vraiment une question à poser à Huma-Num) : quelles méta-données et données son importées/exportées sur Nakala. Je pose la question notamment pour les méta-données spécifiques à un type de contenu personnalisés : sont-elles ignorées ? Insérées dans des champs spécifiques et si oui, lesquels ?

# BUGs (URGENT)
 
## EPUB

* Description du bug Epub : si epub activé, alors à l'upload affichage du message suivant :
 DELETE FROM omeka_element_texts WHERE record_type = 'Item' AND record_id = 1771 AND element_id IN (50)DELETE FROM omeka_element_texts WHERE record_type = 'Item' AND record_id = 1771 AND element_id IN (39)DELETE FROM omeka_element_texts WHERE record_type = 'Item' AND record_id = 1771 AND element_id IN (40)DELETE FROM omeka_element_texts WHERE record_type = 'Item' AND record_id = 1771 AND element_id IN (41)DELETE FROM omeka_element_texts WHERE record_type = 'Item' AND record_id = 1771 AND element_id IN (48)
 Fatal error: Class 'Livrable_Tei2epub' not found in /var/www/omeka/plugins/Bookmeka/BookmekaPlugin.php on line 338
* Temporairement, j'ai désactivé l'option "epub" dans la conf du plugin pour pouvoir mener mes tests du plugin
