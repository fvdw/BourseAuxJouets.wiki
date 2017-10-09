====

![Ecran principal après la connexion.](http://francois.bernigaud.free.fr/baj_mars2013/Images/OuvrirCaisse.png)

Le logiciel présenté est destiné à la gestion d'une bourse en dépôt-vente.

Il a été défini et réalisé pour gérer plus précisément des bourses aux jouets. 

Il n'y a probablement pas de limitation pour l'utiliser pour des bourses aux skis, aux vélos et à toutes sortes d'autres choses mais il n'a pas été testé dans ces autres contextes.
## Les étapes
Pour réaliser une bourse il faut :
 1.  [Installer les moyens matériels et logiciels](Plate-forme)
 1.  Initialiser la bourse
 1.  Recueillir les dépots
 1.  Vendre les articles
 1.  Effectuer les opérations de clôture

Une bourse fait intervenir des participants des déposants, et des acheteurs, mais seuls les participants utilisent le logiciel.

La phase de préparation de la bourse consiste essentiellement à déclarer les participants, initialiser les fonds de caisse et saisir quelques paramètres notamment le taux du prélèvement appliqué aux articles.

Vient ensuite la phase des dépôts, puis la vente puis la restitution et enfin la clôture.

Les fonctions sont présentées plus en détails dans les pages de ce wiki, voici quelques caractéristiques du logiciel, importante à connaitre par une association qui veut estimer si le logiciel répondrait à ses besoins pour organiser une bourse.
##La solution technique
D'un point de vue technique, la solution fonctionne en mode web, c'est à dire qu'elle est prévue pour être utilisée depuis un navigateur ( de ce fait elle peut utilisée depuis un PC sous windows, un Mac ou une station Linux).

Les données sont gérées dans une base MySQL sur un serveur.

Il faut donc avoir accès à un serveur Web, il peut être installé localement le temps de la bourse ou être hébergé à l'extérieur.
Ce point est discuté plus en détail dans la page suivante : [Plate-forme matérielle](Plate-forme)
##Les concepts sous-jacents
Les acteurs impliqués sont les déposants, les participants et les acheteurs.

Voici quelques règles de gestion importantes :
 * Un déposant est identifié par son nom et son téléphone, toutes les autres informations sont facultatives.
 * Un article est identifié par un numéro de dépôt et un numéro d'article.
 * Les acheteurs ne sont pas identifiés dans l'application, sauf s'ils demandent une facture.
 * La restitution indique le montant du au déposant et le nombre d'article non vendu à récupérer.

##Comment est géré le logiciel
Le logiciel initialement développé par François Van de Weerdt sous licence GPL pour l'association de parents de l'école Victor Hugo à Heillecourt (54) a été versé dans un projet de logiciel sur le serveur GitHub.

Cette organisation permet à tous ceux qui le souhaitent de contribuer à la vie de la solution. Les contributions peuvent être de toutes sortes : Demandes d'évolutions, rédaction de la documentation, développement de modules complémentaires, ...
