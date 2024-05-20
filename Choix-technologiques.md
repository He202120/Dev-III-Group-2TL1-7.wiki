# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

## **Express**

## 1.1 Justification du choix 

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres.  Le choix effectué ne doit pas être trivial.  

### Nous avons choisi Express
- car des frames work tel que Django, Rails, Laravel possèdent des paquets directement configurés donc nous évitons d’avoir une surcharge inutile dans notre code pour quelque chose que nous n’utiliserons jamais.  
- car notre projet est beaucoup plus orienté microservices alors que les autres framworks sont plus orientés MVC.  
- car Node.js utilise le moteur JavaScript V8 de Google pour l’interprétation de Node.js. Le moteur facilite la transformation du code JavaScript en code machine et permet une mise en œuvre efficace du code. 

## **Sources utilisées**

* Jessica Clark (2022), Les 10 principaux frameworks backend. Consulté le 29 février 2024, à l'addresse https://blog.back4app.com/fr/frameworks-backend/
* Danoweb (2022), Pourquoi utiliser Express comme framwork. Consulté le 29 février 2024, à l'addresse https://www.reddit.com/r/node/comments/uueesz/quelquun_peutil_expliquer_pourquoi_vous/fr/
* Huzefa Chawre (2024), Top 10 Backend Frameworks in 2024. Consulté le 29 février 2024, à l'addresse https://www.turing.com/resources/backend-frameworks


# 2. Backend :  

## MongoDB   

Nous avons choisi MongoDB pour plusieurs raisons :

### Niveau de performance :   

* Plus rapides lors de l'exécution des requêtes grâce au fait qu'il stocke ses données dans la mémoire vive de l'hôte.      
* Il est basé sur des documents et est utilisé pour stocker de grands volumes de données.   

### Disponibilité et simplicité :

* Bon système d'indexation qui facilite l'accès aux données.     
* Offre une syntaxe d'utilisation simple qui est beaucoup plus facile à comprendre.   

### Documentation :   

* MongoDB offre une documentation précise.  

### Flexibilité :   

* Possède une architecture schématique dynamique qui fonctionne avec des données et un stockage non structurés.   
* Dispose d'un modèle de base de données flexible qui s'adapte à des changements lors des évolutions du projet.   

## comme sources   

**WisdomInterface** https://fr.wisdominterface.com/blogs/comprendre-les-avantages-et-les-inconvenients-de-mongodb/   


# 3. Frontend  

## React

## Nous avons choisi d'utiliser React parce que…    
 

### Flux de travail de développement mature et simple à comprendre  
* Il offre une interface de développement optimisée ainsi qu'un langage de codage efficace pour la bibliothèque  
* Les composants et les concepts de React sont vraiment simples à comprendre, il n'y a donc pas beaucoup de courbe d'apprentissage.  

###  Flexibilité et compatibilité ultimes  
* Il y a une contribution significative de la communauté étendue et établie de longue date.   
* Il permet de générer les sites web statiques et de gérer le rendu côté serveur, le tout en suivant des directives et des philosophies de développement Web React simples et similaires.  

### Réutilisation sans problème des composants  
* Permet la possibilité de réutiliser les composants, ce qui évite d'écrire le code à partir de zéro, ce qui permet d'économiser du temps et de l'argent.  
* La modification du code dans un composant n'affecte pas les autres parties de l'application.  

### Haute performance renforcée par le DOM virtuel   
* Les manipulations virtuelles du DOM se font en interne, de manière autonome, ce qui économise considérablement les ressources matérielles.
* Le Virtual Document Object-Model permet de créer des applications web légères et évolutives.

### Test facile 
* La structure claire de React facilite le test des composants et du code d'interface utilisateur.    

## comme sources  
CONSEILS, EMPLOI & TECH https://mobiskill.fr/blog/conseils-emploi-tech/pourquoi-utiliser-react-pour-le-developpement-web-en-2022/  
tech, méthodes et dernières actus https://www.bocasay.com/fr/avantages-reactjs-developpement-web/  


# 4. Autres choix

## vite

Vite est principalement un outil de développement front-end, mais il peut être utilisé efficacement dans un projet utilisant Express pour le back-end. Voici les principaux avantages et le but de son utilisation :

### But

- **Développement Front-End Rapide** : Vite permet un développement front-end extrêmement rapide et efficace grâce à son rechargement à chaud instantané et son temps de démarrage quasi instantané.
- **Optimisation de la Production** : Vite optimise les fichiers de production (HTML, CSS, JavaScript) avec des techniques modernes comme le code splitting et la minification.

### Avantages

### Rechargement à Chaud Ultra-Rapide
Vite utilise les modules ECMAScript natifs pour permettre un rechargement rapide et instantané des modifications de code en développement.

### Temps de Démarrage Réduit
Contrairement à d'autres outils, Vite ne nécessite pas de bundling en développement, ce qui réduit considérablement le temps de démarrage du serveur de développement.

### Intégration Transparente avec Express
Vite peut construire et optimiser les fichiers front-end que le serveur Express peut servir, facilitant ainsi l'unification des environnements de développement front-end et back-end.

### Optimisations de Production
Vite utilise Rollup pour créer des bundles optimisés, et prend en charge le chargement différé (lazy loading) pour améliorer les performances de l'application en production.

### Simplicité de Configuration
Vite est simple à configurer et s’intègre bien avec des projets existants sans nécessiter de restructuration majeure.


## React-bootstrap 

### Pourquoi Utiliser React Bootstrap pour le CSS

React Bootstrap est une bibliothèque qui permet d'intégrer les fonctionnalités de Bootstrap dans des applications React. Voici les principaux avantages et le but de son utilisation :

### But

- **Utilisation Facile des Composants Bootstrap** : React Bootstrap facilite l'intégration des composants prêts à l'emploi de Bootstrap dans des applications React, ce qui accélère le développement et garantit une cohérence visuelle.

- **Compatibilité avec React** : React Bootstrap est conçu spécifiquement pour fonctionner avec React, ce qui signifie qu'il est facile à intégrer dans des projets React existants et qu'il profite des fonctionnalités de React telles que les propriétés, les états et le cycle de vie des composants.

### Avantages

### Utilisation Simplifiée des Composants Bootstrap
React Bootstrap fournit une API simple et intuitive pour utiliser les composants Bootstrap dans des applications React, ce qui permet aux développeurs de créer des interfaces utilisateur réactives et esthétiques sans avoir à écrire de CSS personnalisé.

### Compatibilité avec React
Étant conçu spécifiquement pour React, React Bootstrap offre une intégration fluide avec les fonctionnalités de React telles que les props, les états et les événements, ce qui facilite le développement d'applications réactives et dynamiques.

### Modularité
React Bootstrap est modulaire, ce qui signifie que les développeurs peuvent choisir de n'importer que les composants nécessaires à leur application, réduisant ainsi la taille du bundle final et améliorant les performances de l'application.

### Personnalisable
Bien que React Bootstrap offre une sélection de composants prêts à l'emploi, il est également possible de personnaliser ces composants en utilisant des props pour modifier leur apparence ou leur comportement, offrant ainsi une flexibilité supplémentaire pour répondre aux besoins spécifiques de l'application.

### Écosystème Actif
React Bootstrap bénéficie d'un écosystème actif de développeurs et de contributeurs, ce qui se traduit par une documentation complète, des mises à jour fréquentes et un support communautaire pour résoudre les problèmes et répondre aux questions des utilisateurs.

