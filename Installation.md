Pour installer le logiciel :
###Prérequis
 MySQL version > 5.0

 PHP version > 5.0
###Installation
1. Dézippez l'archive dans le répertoire de votre site (sous XAMPP c'est 'htdocs', sous winamp c'est 'www', ...)
2. Créez une base de données (vide) "bourse" -par exemple- sur votre serveur mysql : 
3. Sous le répertoire "install", vous trouverez les fichiers struct_baj.sql sp_etat_caisse.sql et init.sql. Exécutez dans l'ordre les 3 scripts suivants
	* **struct_baj.sql**  = création des tables
	* **sp_etat_caisse.sql** = création d'une fonction SQL (pour l'état des caisses notamment)
	* **init.sql** =  insertion des données minimales
4. Mettez à jour le fichier inc/settings.php  
* Ajustez les paramètres et le nom de la base de données.
* Selectionnez la méthode d'impression (voir plus bas) des bons de dépôts et factures. 

5. Lancez l'application depuis votre navigateur (FireFox de préférence), le nom de connexion est "_admin_" et son mot de passe est "_baj_".

Passez ensuite à l'étape de configuration :


####Méthode d'impression
Le logiciel bourse peut imprimer les bons de dépôt (et accessoirement les factures) de 2 façons :
* Directement : qui vous cliquez sur "imprimer" une nouvelle fenêtre s'ouvre avec le contenu du bon "prêt à imprimer". Celà signifie que le poste de  travail est connecté à une imprimante.
* En PDF : Dans ce cas les bon de dépôt et factures à imprimer sont générés au format PDF et enregistré dans un répertoire de votre choix (spécifié dans inc/settings.php). Ensuite, pour imprimer il faut se rendre dans ce répertoire et traiter les fichiers PDF

Cette option est configurée dans le fichier inc/settings.php

    // Si on veut produire des PDF pour les bons de dépôts et facture 
    //    --> définir PDF_DIR : string path des fichiers PDF
    //        NOTE : PDF_DIR doit se terminer par  '/'  
    //        NOTE 2 : Sous Unix/Linux veuillez à donner les droits d'accès à ce répertoire !
    // Si on veut utiliser les impression depuis les pages HTML
    //    --> définir PDF_DIR : 0 (ou False)  OU NE PAS DEFINIR (en plaçant un # en tout début de ligne)
    # define('PDF_DIR', './spool_pdf/');     
    define('PDF_DIR', 0);     // impression directe depuis le navigateur

Pour les premiers tests utilisez  define('PDF_DIR', 0); 



##[[Configuration]]
Depuis la page d'accueil, cliquez sur "Gestion", depuis la page de gestion cliques sur "Réinitialisation de la Bourse", confirmez, et vous accédez à la configuration de votre bourse (aux jouets).

**Les zones suivantes sont à valoriser** 
* _Nom de l'association_ : C'est la raison sociale de votre association ce texte apparaitra dans les documents (bons de dépôt, factures) générés par l'application.
* _Adresse de l'association_ : Adrese postale de l'association qui apparaîtra sur les factures.
* _Nom de la bourse (événement)_ : Nom de l'évènement (par Ex Bourse aux Vêtements de La Bastide...)
* _Marge_ : Marge perçue par l'association sur les ventes (par Ex si on choisi 10% sur un article vendu 10€, l'association perçoit 1€ et le vendeur perçoit 9€)
* _Nombre de caisses_ : Il faut fixer le nombre de caisses qui seront ouvertes lors de la vente. En choisissant "4" on défini 4 postes de travail. Chacun est numéroté (de 1 à 4). En respectant cette numérotation, les décomptes des caisses sont très rapidement effectués (et tombent juste !).
* _Texte imprimé au bas du reçu déposant_ : Sur le bon de dépôt destiné au déposant (reçu), on peut ajouter un texte (par Exemple : La restitution et le solde se feront le dimanche 25/6 entre 19h et 21h).


