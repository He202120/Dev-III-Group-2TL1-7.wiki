# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API

Création de 2 chemin /api/v1 avec /admin pour toutes les routes dédié au admin (entraineur) et /user pour tout les utilisateurs (joueurs de foot)

## 2. Documentation de l'API

![image](https://github.com/He202120/Dev-III-Group-2TL1-7/assets/115943634/844ffc44-6bb7-4c3d-9e02-f9db18c62026)
![image](https://github.com/He202120/Dev-III-Group-2TL1-7/assets/115943634/72f7f7c8-c4aa-40bc-9e37-a3763b9cea5b)


## 3. Outils utilisés pour développer et tester l'API 

* Utilisation de Redux-ToolKit pour centralisé les route et et pouvoir les réutilisé grâce à des mutations.
* Mise en place de Winston pour l'affichage des logs.
* Mise en place de swagger pour lister les routes.
* Utilisation de express-rate-limit et express-slow-down pour gérer les fréquences des requêtes a l'API.
* Utilisation de Morgan pour l'affichage des logs des requêtes de l'API en console.
* Mise en place de Dotenv pour utiliser un fichier .env.
* Mise en place de base-error-handler pour générer des erreurs en cas de problème avec l'API.
* Utilisation express-async-handler, middleware pour gérer les exceptions à l’intérieur des routes express asynchrones et les transmettre à vos gestionnaires d’erreurs express.
* Utilisation de Mongoose pour interagir plus facilement avec MongoDB.

