# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

Hébergement du server sur le vps uttilisé en admin 2. Le vps étant déjà sécurisé, il a été assez simple de déployé notre projet dans un container docker contenant un server Nginx. Nous avons choisit le server Nginx car nous connaissions déjà la manière pour bien le configurer grâce au cours de madame Van Den Schrieck en admin 2. De plus cela ne nous coute rien personnellement car le vps appartient à l'école. Mais nous avons tout de même acheté un nom de domaine .XYZ pour le coup de 2€ par an.

## 2. Technique de déploiement

![image](https://github.com/He202120/Dev-III-Group-2TL1-7/assets/104717728/0236af99-fc7f-4ed5-8011-c830553b414a)    
  
Pour déployer notre site web, nous avons suivi les étapes suivantes :   

**Utilisation d'un VPS sécurisé :**  

Nous avons choisi un VPS (Virtual Private Server) et avons pris des mesures pour le sécuriser. Cela inclut la configuration des pare-feux, la mise à jour des logiciels système, et la mise en place de mesures de sécurité comme l'utilisation de SSH avec authentification par clé.   
Création d'un fichier docker-compose :    

Nous avons créé un fichier **docker-compose.yml** pour orchestrer les différents conteneurs nécessaires au fonctionnement de notre site. Ce fichier comprend :   
**Nginx pour le frontend** : Nginx sert de serveur web pour servir les fichiers statiques du frontend.    
**MongoDB pour la base de données :** MongoDB est utilisé comme base de données pour stocker les données de notre application.  
**API Node.js :** Un conteneur pour notre API développée en Node.js, qui interagit avec la base de données MongoDB et fournit les données nécessaires au frontend.  
**Mise en place du réseau Docker :**  

Nous avons configuré un réseau Docker personnalisé pour permettre une communication sécurisée et efficace entre les conteneurs. Cela garantit que les conteneurs peuvent communiquer entre eux tout en étant isolés des autres services exécutés sur le même hôte.   

**Configuration de Nginx :**  

Nous avons personnalisé le fichier de configuration Nginx (nginx.conf) pour gérer les requêtes vers notre frontend et pour faire le proxy vers notre API Node.js.   
**Déploiement et gestion :**   

Après avoir configuré le ```docker-compose.yml```, nous avons utilisé la commande docker-compose up -d pour déployer les conteneurs en arrière-plan. Nous avons également mis en place des scripts pour faciliter la mise à jour et la gestion des conteneurs. 



## 3. Automatisation (CI/CD)


