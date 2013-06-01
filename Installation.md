Pour installer le logiciel :
###Prérequis
 MySQL version > ???

 PHP version 5.2
###Installation
* Dézippez l'archive dans le répertoire de votre site (sous XAMPP c'est 'htdocs', sous winamp c'est 'www', ...)
* Créez une base de données (vide) "bourse" -par exemple- sur votre serveur mysql : 
* Sous le répertoire "install", vous trouverez les fichiers struct_baj.sql et init.sql, exécutez les scripts (struct_baj.sql puis init.sql) sur votre base de données.
* Ouvrez le fichier inc/settings.php : Ajustez les paramètres de votre base de données.
* Lancez l'application depuis votre navigateur (FireFox de préférence), le nom de connexion est "admin" et son mot de passe est "baj".

Passez ensuite à l'étape de configuration :

##[[Configuration]]
Depuis la page d'accueil, cliquez sur "Gestion", depuis la page de gestion cliques sur "Réinitialisation de la Bourse", confirmez, et vous accédez à la configuration de votre bourse aux jouets. 
Il est nécessaire de fixer le nombre de caisses qui seront ouvertes lors de la vente. a Heillecourt, nous ouvrons 4 caisses c'est à dire 4 postes de travail chacun est numéroté (de 1 à 4). En respectant cette numérotation, les décomptes des caisses sont très rapidement effectués (et tombent juste !).
Les informations "nom de l'association" apparaîtront sur les bons de dépôts et factures (éventuelles).