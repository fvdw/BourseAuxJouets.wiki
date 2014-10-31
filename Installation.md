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
4. Mettez à jour le fichier inc/settings.php avec les paramètres et le nom de la base de données
5. Lancez l'application depuis votre navigateur (FireFox de préférence), le nom de connexion est "_admin_" et son mot de passe est "_baj_".

Passez ensuite à l'étape de configuration :

##[[Configuration]]
Depuis la page d'accueil, cliquez sur "Gestion", depuis la page de gestion cliques sur "Réinitialisation de la Bourse", confirmez, et vous accédez à la configuration de votre bourse (aux jouets).

**Les zones suivantes sont à valoriser** 
* _Nom de l'association_ : C'est la raison sociale de votre association ce texte apparaitra dans les documents (bons de dépôt, factures) générés par l'application.
* _Adresse de l'association_ : Adrese postale de l'association qui apparaîtra sur les factures.
* _Nom de la bourse (événement)_ : Nom de l'évènement (par Ex Bourse aux Vêtements de La Bastide...)
* _Marge_ : Marge perçue par l'association sur les ventes (par Ex si on choisi 10% sur un article vendu 10€, l'association perçoit 1€ et le vendeur perçoit 9€)
* _Nombre de caisses_ : Il faut fixer le nombre de caisses qui seront ouvertes lors de la vente. En choisissant "4" on défini 4 postes de travail. Chacun est numéroté (de 1 à 4). En respectant cette numérotation, les décomptes des caisses sont très rapidement effectués (et tombent juste !).
* _Texte imprimé au bas du reçu déposant_ : Sur le bon de dépôt destiné au déposant (reçu), on peut ajouter un texte (par Exemple : La restitution et le solde se feront le dimanche 25/6 entre 19h et 21h).
