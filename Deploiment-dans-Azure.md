# Requis
* Un compte microsoft azure
* Git

## Creer la base de données
Dans votre portail Azure, aller dans la section SQL database et selectionner Add.
Vous devriez maintenant avoir un wizard de creation de base de donnees semblable a celui-ci:

![Console de creation de base de Donnees](https://imgur.com/fnSnhzX)

Si vous n'avez pas deja de serveur de base de donnees dans azure, vous devrez en creer un nouveau:

![Console de creation de serveur de DB](https://imgur.com/J9CvpUP)

Vous devrez creer un **compte administrateur** et lui assigne un **mot de passe**. Garder en note ces informations, elle vous seront utile plus tard.
Ensuite, aller recuper la connection strings pour votre base de donnee, dans la console de gestion de la base de donnees.

![Console de gestion de base de donnees, section Connections String](https://imgur.com/JWWjfFE)

## Creer l'application
Dans la section App Services de Azure, selection "Add" et choisiez creer une Web App. Vous pouvez maintenant choisir le nom de votre web app et lui assigner une subscription. Pour le ScavengerHunt, il faut selectionner **windows** comme OS. Creer votre application

![Exemple de configuration valide](https://imgur.com/A4DicG9)

Maintenant que l'application a ete creer, il faut la configurer. Dans un premier temps, nous allons dans la section Application settings et ajouter la **connection string** que nous avons recuperer pendant la creation de la base de donnees. Il faut remplacer **__{your_username}__** par le nom d'usager et **{your_password}** par le mot de passe dans la connection string. Nommer cet connections string **ScavengerHuntContext**.

![Application Settings dans Azure](https://imgur.com/UrHtM6M)

Il faut maintenant configurer le deploiment de l'application. Pour sa simpliciter, j'ai selectionner l'option **Git local** et **kudu** comme builder.
Ensuite, il vous faudra creer vos identifiant de deploiment.Pour ce faire, selectionner Deployment Credentials. Dans la section User Credentials creer un usager pour le deploiment.

![Creation d'un usager de deploiment](https://imgur.com/2I4xLNs)

Apres avoir creer l'usager, noter le **Git clone URL**.

Finalement, vous pouvez maintenant deployer votre application. Pour ce faire, a partir de votre Shell preferer (sa fonctionne super bien a partir de Azure Cloud Shell):

`git clone https://github.com/scarpentier/ScavengerHunt.git`

`git remote add azure [git clone URL]`

`git push azure master`

Apres quelque minute, vous devriez etre en mesure d'acceder a votre ScavengerHunt!
