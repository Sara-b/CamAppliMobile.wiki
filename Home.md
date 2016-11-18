Welcome to the CamAppliMobile wiki!

Fonctionnalités mises en place : 
- Inscription
- Connexion
- Déconnexion
- Modification des infos utilisateur
- Gestion des droits des utilisateurs
- Affichage du dashboard (mise à jour en temps réel pour ajout/état/suppression)
- Possibilité d'ajouter des caméras au compte
- Actions sur les caméra : allumer, éteindre et tourner
- Possibilité de modifier le nom d'une caméra
- Possibilité d'ajouter, supprimer ou modifier les utilisateurs d'une caméra avec un droit 
- Enregistrement des actions sur les caméras dans les logs
- Actualisation en temps réel des logs

Difficultés et objectifs non aboutis :
- Apprentissage de Ionic/AngularJS
- Logique de Sails
- Mise en place des websockets : nous avions tout commencer avec des requêtes HTTP, nous avons donc perdu un peu de temps pour faire les adaptions via des websockets. De plus nous n'avons pas pu les finaliser au maximum, notamment dans le cas d'une utilisation de l'application en simultanée avec différents utilisateurs connectés (le cas de l'ajout d'un utilisateur sur une caméra n'est pas géré)
- Architecture assez complexe avec le UserCameraRole qui joint trois tables
- L'appli mobile n'est pas très sécurisée et les messages d'erreur ne sont pas catché

=> En conclusion nous aurions aimé finaliser la mise en place des websockets pour les connexions multiples, améliorer la sécurité et l'expérience utilisateur. Nous sommes cependant très contents des fonctionnalités que nous avons pu mettre en place avec par exemple une bonne gestion des utilisateurs et de leurs droits sur les caméras, des logs, ainsi que du servo moteur que l'on peut tourner depuis une page caméra.
