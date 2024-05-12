# Documentation technique de RemindR

Pour cette application web de gestion de rappels nous avions besoin de pouvoir gérer la relation entre les routes au travers d'une interface. Nous avons donc choisi d'utiliser NodeJS ainsi que certaines extensions pour suivre un modèle MVC :

* Prisma : Création et communication avec la base de données depuis du langage JavaScript (Modèle)
* Handlebars : Générateur de templates HTML (Vue)
* ExpressJS : Gestion du site en général (Contrôleur)

## Organisation des fichiers et dossiers

Pour garder une hiérarchie de fichiers propre et basée sur le modèle MVC nous avons sectionné tout le code en module pour facilement retrouver quel module fait quoi et quel fichier modifier pour ajouter une fonctionnalité

Nous avions donc une hiérarchie avec 3 dossiers principaux et un fichier `server.js`. Les 2 premiers; Controllers et Routers contiennent des fichiers JS alors que le dernier dossier; Views contient des fichiers handlebars.
Cet outil nous a permit de séparer la partie HTML qui est récurrente sur toutes les pages (header et footer) de celle qui diffère à chaque page (ex: tableau de rappels, formulaires, etc..). Cette fonctionnalité permet de ne pas charger trop de fichiers et d'éviter la répétition de contenu HTML.

## Organisation de l'application

Au niveau de la hiérarchie du site et du parcours utilisateur il est assez simple. Lorsque l'utilisateur arrive sur le site il lui est demandé de s'inscrire ou de se connecter. Une fois cette étape faite il a enfin accès à ses rappels comme sur cette exemple : 

![image](https://github.com/Bigdil25007/Remindr/assets/63930275/672f6c4e-85e2-4b9d-bc12-43f2f936043e)

Depuis ce dashboard, l'utilisateur peut accéder aux groupes auxquels il appartient en cliquant sur le nom du groupe pour atterrir sur cette page : 

![image](https://github.com/Bigdil25007/Remindr/assets/63930275/37d60691-9260-420e-9bc3-755cb4094262)

C'est sur cette page que l'utilisateur pourra voir ses informations comme les rappels (dépassés ou non) triés dans leur ordre de priorité et la liste de membres. Il peut aussi rajouter depuis cette page des rappels, des membres, compléter des rappels et les modifier ou supprimer. Tout ces actions sont faites sur cette route sauf la modification et création d'un rappel qui envoie sur ce formulaire : 
(Attention : vérifier que votre navigateur est mis à jour sinon vous ne pourrez pas choisir l'heure d'échéance en plus de la date)

![image](https://github.com/Bigdil25007/Remindr/assets/63930275/d57081eb-4f72-42d7-a306-8113d405cf4b)

Pour permettre d'appliquer des effets aux descriptions nous avons utilisé l'éditeur QuillJS qui offre plusieurs options.


## Gestion d'erreurs

Nous avons aussi ajouté un système de message d'erreurs pour éviter que l'utilisateur soit perdu s'il remplit mal une information :

![image](https://github.com/Bigdil25007/Remindr/assets/63930275/0a4c5229-b301-4616-ab73-c3527f2b8eb3)


***


## Sécurité au sein de l'application

L'application a été faite pour ne pas être exploitée de façon malhonnête et d'accéder a des données non autorisées. Par exemple tous les routes permettant d'afficher ou modifier des données vont d'abord demander une vérification des droits de l'utilisateur. Il est donc impossible de manipuler l'url pour outrepasser les sécurités. 
Au niveau des formulaires nous avons prévu les attaques par injection SQL. En effet Prisma assure une sécurité à ce niveau là. 
Nous assurons aussi la sécurité des utilisateurs en hashant leur mot de passe.
