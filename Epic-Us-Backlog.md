# 1. Liste des utilisateurs

_[La descriptions des différents types d'utilisateurs de l'application, par exemple :
]_
* Administrateur : [Explication du métier]

* Client connecté : [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

* Secrétaire: [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

# 2.EPICS

# EPIC-01
## Gestionnaire de joueurs
### Informations
Rédiger par : Ciamala Kombe Greg

Rajouter le : 22/02/2024

### Description
Le client aimerait avoir un outil pour facilité la gestion des joueurs (et autres) du club, on parle ici par exemple d'un accès à toutes informations qui aurait une importance pour le club. On doit pouvoir modifier, afficher et planifier les cadres lié aux joueurs ainsi qu'attribuer des status en fonction des circonstances.

***

## User Stories
`Tableau d'affichage (Primaire)`
> En tant que client, j'aimerai pouvoir afficher dans un tableau la liste des joueurs du club, l'entraineur ainsi que leurs status afin de pouvoir rapidement m'informer sur eux.

```
1. Afficher un tableaux avec la liste des joueurs + entraineur.
2. Trier le tableau sur chaque colonnes
3. Pouvoir interagir (clique) avec les profils
```

`Informations visé d'un joueur (Primaire)`
> En tant que client, j'aimerai pouvoir afficher toutes les informations lié aux joueurs en cliquant sur son profil dans la liste d'affichage afin de pouvoir analyser en profondeur les données et caractéristiques d'un joueur pour prendre des décisions.

```
1. Un bouton pour ouvrir le mode modifications dans une autre page
2. Afficher des informations physiologiques
3. Afficher différentes statistiques lié aux postes, prestations,...
4. Afficher statistiques sur plusieurs formes (texte, graphe, etc.)
5. Pouvoir filtrer les statistiques (sur une période, dans quel championnat, etc.)
6. Afficher les données général du joueurs (Adresse, téléphone, mail, nationalité, etc.)
```

`Tests physiologiques (Secondaire)`
> En tant que client, j'aimerai pouvoir rajouter des joueurs aux gestionnaires via à des tests physiologiques afin de pouvoir déterminer si les joueurs voulant s'inscrire ont un niveau suffisant pour rejoindre l'équipe.

```
1. Lancer des tests physiologiques
2. Rajouter les informations général du joueur qui passe les tests
3. Mécanisme pour tester les capacités physiques du joueurs
4. Pouvoir indiquer des données supplémentaire sur les demandes du joueurs (salaires, postes de jeu, Régime alimentaire, etc.)
```

`Tableau d'attente (Secondaire)`
> En tant que client, j'aimerai avoir sur le côté, un tableau similaire avec l'affichage mais ce dernier ne sert qu'à retirer ou accepter les joueurs ayant passer les tests physiologiques. Cela permettra de mieux organiser la répartition des tâches ainsi que le suivi des joueurs s'inscrivant.

```
1. Afficher la liste des joueurs ayant passer les tests physiologiques (voir US ci-dessus)
2. Pouvoir refuser les tests et retirer le passage du joueur de la liste
3. Pouvoir accepter les tests et ainsi rajouter le joueur à la liste d'affichage principale
4. Un popup doit apparaitre après qu'une décision soit prise pour un joueur (voir user story ci-dessous)
```

`Message automatique (Tertiaire)`
> En tant que manager d'équipe, j'aimerai pouvoir envoyé des message automatique à chaque joueurs en fonction d'une sélection proposé dans un pop up afin de pouvoir rapidement leur répondre à leur inscription et ainsi accélérer les processus de recrutement.

```
1. Afficher un pop up une fois une décision prise pour l'un des inscrit
2. Une sélection de proposition pour leur acceptation ou refus doivent apparaitre sur le pop up.
3. Un message est automatiquement créer en fonction des proposition sélectionnez (algorithme d'écriture fixe)
4. Le message est envoyé comme par mail au joueur
```

`Informations à modifier (Secondaire)`
> En tant que client, j'aimerai pouvoir modifié les données lié aux joueurs (et autres si nécessaires) en cas d'encodage érroné.

```
1. Une page de modification ouvert via l'interface d'information (Voir user Story primaire)
2. Modifier toutes informations physiologique (âge, poids, tailles, etc.)
3. Modifier toutes informations statistiques (Buts par match, passes total, nombre de match joué, postes, etc.)
4. Pouvoir retirer un joueur de la liste d'affichage (Remit dans attente ou effacer complètement)
5. Modifier le status du joueur (voir les status ci-dessous)
6. Un système de confirmation pour toute actions (modifications ou suppressions)
```

|Status|Description|
|:-----|:---------:|
|Disponible|Prêt à jouer les matchs|
|Indisponible|Aucune interactions possible pour le moments|
|Blessé|Blessures présentes, restrictions sur les matchs pouvant être jouer en fonction du type de blessure|
|Révision|Tests nécessaires ou en cours, on peut le définir comme disponible si nécessaire|
|En prêt|Joueur non-présent dans le cadre du club pour le moment|

## Critères d'acceptation
* [ ] La page doit pouvoir afficher la liste des joueurs (+ autres) présent et en attentes, ainsi que leur status et quelques informations supplémentaire
* [ ] Le tableau d'affichage doit être interactif, les cliques sur les profils doivent nous renseigné sur des informations supplémentaire
* [ ] Un système de passage des joueurs via aux tests physiologiques doit être implémenter
* [ ] On doit pouvoir modifier certaines données encodées ultérieurement
* [ ] Le tableau d'attente doit être interactif, l'on doit pouvoir y accepter ou refuser des personnes dans le club
* [ ] Les status doivent être mis à jour pour toute le site en cas de changement

## Maquette général
![Untitled](https://github.com/He202120/Dev-III-Group-2TL1-7/assets/92528653/4d762201-aeeb-48b9-8b8a-63b55930f26f)
***

# EPIC-02
## Composition des équipes 
### INFORMATIONS 
Rédiger par : Charlier Martin  

Rajouter le : 25/02/2024

### 1. DESCRIPTION
Notre client souhaiterait avoir une interface lui permettant d'établir, supprimer et modifier des compositions d'équipe afin de mieux prévoir les plans de jeux lors des matches compétitifs. On doit être capable d'avoir une liste des joueurs sélectionnés, une liste avec des formations (4-4-2, etc.), pouvoir rajouter modifier ou supprimer des formations.  

### 2. MAQUETTES
![image](https://github.com/He202120/Dev-III-Group-2TL1-7/assets/92528729/54429b1c-5689-42ed-a402-0cd022db5ed0)

### 3. USER STORY
#### liste des compositions
> En tant que client, j'aimerai pouvoir afficher dans une liste déroulante des compositions du club et pouvoir modifier, supprimer et ajouter une composition.


* [ ] Afficher une liste déroulante des compositions.
* [ ] Trier la liste avec la composition la plus récente.
* [ ] Pouvoir interagir (sélectionner) avec les compositions.
* [ ] Ajouter, modifier et supprimer des compositions.
* [ ] Lors du clique la compositions s'affiche directement.

#### liste des formations
> En tant que client, j'aimerai pouvoir afficher dans une liste déroulante des formations et pouvoir modifier, supprimer et ajouter une composition.


* [ ] Afficher une liste déroulante des formations.
* [ ] Pouvoir interagir (sélectionner) avec les formations.
* [ ] Ajouter, modifier et supprimer des formations.
* [ ] Lors du clique les cases de la formation s'affiche directement.

#### liste des joueurs 
> En tant que client, j'aimerai pouvoir afficher la liste des joueurs qui sont sélectionné. Ainsi qu'une petite carte avec quelques informations sur ces statistiques et de pouvoir les disposer à l'aide d'un drag and drop sur le terrain des composition.

* [ ] Afficher une carte pour le joueur avec quelques statistiques.
* [ ] Pouvoir interagir (drag and drop) avec les cartes des joueurs.
* [ ] La liste contient uniquement les joueurs sélectionnés.
* [ ] Respecter le rôle des joueurs (pas de défenseur au gardien).

#### fonctionnalités supplémentaires
> En tant que client, j'aimerai pouvoir avoit des fonctionnalités supplémentaires pour améliorer l'expérience utilisateur.

* [ ] Un bouton pour avoir plus d'information sur un joueur.
* [ ] Avoir des cases préconfigurées pour faciliter le drag and drop des joueurs.
* [ ] Peut-être la possibilité de changer l'image de fond (terrain).

## Critères d'acceptation
* [ ] La page doit pouvoir afficher la liste des joueurs, ainsi que quelques informations supplémentaire.
* [ ] Le tableau d'affichage doit être interactif, les cliques sur les profils doivent nous renseigné sur des informations supplémentaire.
* [ ] La liste des formations sera déjà compléter avec un bon nombre de formation venant d'une api.
* [ ] On doit pouvoir modifier certaines données encodées ultérieurement.
* [ ] La liste des joueurs doit être celle des sélectionnés.
* [ ] On doit pouvoir enregistrer une composition qui sera directement stocké dans la liste.

***

# Epic-03  
## Gestion du Recrutement et Inscription des Joueurs  
### Informations
Rédigé par : Zanmo Wilfried     

Rajouter le : 23/03/2024   

## Introduction
la  gestion du recrutement et inscription des joueurs vise à créer un processus transparent et efficace pour permettre aux personnes intéressées de rejoindre le club. Cette fonctionnalité sera intégrée au site web du projet, offrant ainsi un accès facile et intuitif pour les futurs membres.

## Périmètre de l'épic
Ce projet comprendra les fonctionnalités suivantes :
1. **Formulaire d'inscription :** Un formulaire en ligne sera mis en place pour que les nouveaux joueurs puissent soumettre leurs informations personnelles et sportives pour être considérés comme membres potentiels.
2. **Processus de validation :** Un processus de validation sera intégré pour vérifier les informations soumises par les candidats et s'assurer qu'ils répondent aux critères d'admission du club.
3. **Gestion des demandes :** Un tableau de bord administratif sera développé pour permettre aux responsables du club de gérer et suivre les demandes d'inscription.
4. **Communication automatisée :** Des notifications automatiques seront envoyées aux candidats pour les informer de l'état de leur demande et des étapes à suivre.

## Critères d'acceptation
Pour considérer cet épic comme terminé et pleinement fonctionnel, les critères suivants doivent être respectés :
1. Le formulaire d'inscription doit être facile à remplir et accessible depuis la page d'accueil du site.
2. Le processus de validation doit être robuste et sécurisé, en vérifiant l'authenticité des informations fournies.
3. Le tableau de bord administratif doit permettre une gestion efficace des demandes d'inscription, avec des fonctionnalités telles que le tri, la recherche et la modification des données.
4. Les notifications automatiques doivent être envoyées en temps opportun à chaque étape du processus d'inscription.

## User Stories
1. **En tant que visiteur du site**, je veux pouvoir accéder facilement au formulaire d'inscription depuis la page d'accueil afin de soumettre ma candidature.
2. **En tant que candidat**, je veux recevoir une confirmation immédiate de la réception de ma demande d'inscription pour avoir l'assurance qu'elle a été prise en compte.
3. **En tant qu'administrateur**, je veux pouvoir vérifier et approuver les demandes d'inscription soumises par les candidats pour maintenir un processus sélectif.
4. **En tant qu'administrateur**, je veux recevoir des notifications automatiques lorsque de nouvelles demandes sont soumises et lorsque des actions sont requises de ma part pour une gestion efficace.
5. **En tant que candidat**, je veux être informé du statut de ma demande d'inscription à chaque étape du processus pour rester informé et engagé.  

##  Maquette Descriptive 

![image](https://github.com/He202120/Dev-III-Group-2TL1-7/assets/104717728/d4b2591c-01d6-4a9b-9b02-c3d948af08cb)


## épic aout 

### Mise en évidence   
Introduisez un onglet "équipements" dans l’application ; il aura pour but de faire interagir le joueur et le staff en charge du matériel, plus précisément pour répondre aux éléments basiques concernant l’équipement des joueurs ou bien si un joueur désir changer de maillot (n’ai plus en bon état) . Les réponses du club vers les joueurs se feront par mail . 

### Côté joueur   
On aura un formulaire contenant différents champs pour les divers articles disponibles et un champ tout particulier : une zone de texte dans laquelle les joueurs peuvent faire des demandes spécifiques si ce dont ils ont besoin ne figure pas sur le formulaire.
Côté administrateur
On aura un tableau qui affichera les différentes demandes des joueurs avec deux boutons :   
* Un bouton pour mettre une demande en priorité. Lorsqu’on clique sur ce bouton, la ligne correspondante sera soulignée en vert.   
* Un bouton pour supprimer la demande si elle a été traitée.   
 
### Epic équipement      
**Critères d'acceptation :**          
* Un onglet "équipements"  est visible et accessible dans l'application.
* Les joueurs peuvent remplir un formulaire pour faire des demandes d'articles.
* Une zone de texte est disponible pour les demandes spécifiques des joueurs.
* Les administrateurs peuvent voir un tableau listant toutes les demandes des joueurs.
* Les administrateurs disposent de deux boutons pour chaque demande :
* Un bouton pour supprimer une demande une fois qu'elle est traitée   

### Tâches :   
**Conception UI/UX**   
* Concevoir l'interface utilisateur pour l'onglet "équipements" côté joueur.
* Concevoir l'interface utilisateur pour l'onglet " équipements " côté administrateur.
* Intégrer une zone de texte pour les demandes spécifiques des joueurs.

### Développement côté joueur   
* Implémenter le formulaire pour les différents articles.
* Ajouter une zone de texte pour les demandes spécifiques.
* Valider les données du formulaire.   

![image](https://github.com/user-attachments/assets/e5db0d7b-a408-4be2-ac8f-60f978063124)   

### Développement côté administrateur  

* Implémenter le tableau listant les demandes des joueurs.
* Ajouter un bouton pour supprimer une demande une fois traitée

**Maquette**  
![image](https://github.com/user-attachments/assets/c6e95302-14b1-4e59-af44-61db4e0350f0)



***

# EPIC-04
## Gestion des événements du club de football
### INFORMATIONS 
Rédigé par : Dimitri Meeùs
Rajouter le : 27/02/2024

### 1. DESCRIPTION
Le club de football souhaite mettre en place une plateforme permettant de gérer les matchs, les sessions d'entraînement et les événements organisés par le club. Cette plateforme doit offrir la possibilité de consulter les événements à venir, de les modifier et de les supprimer selon les besoins.

### 2. MAQUETTES
![Untitledmaquette](https://github.com/He202120/Dev-III-Group-2TL1-7/assets/115943634/5e9b5340-6d10-4721-b3e5-62a25c06298f)

### 3. USER STORIES

#### Calendrier des matchs
> En tant qu'utilisateur, je souhaite pouvoir consulter un calendrier des matchs pour connaître les dates, heures et lieux des matchs à venir.

* [ ] Afficher un calendrier des matchs.
* [ ] Trier les matchs par date croissante.
* [ ] Permettre la consultation des détails d'un match en cliquant dessus.
* [ ] Ajouter, modifier et supprimer des matchs.

#### Calendrier des sessions d'entraînement
> En tant qu'utilisateur, je souhaite pouvoir consulter un calendrier des sessions d'entraînement pour connaître les horaires et les lieux des entraînements à venir.

* [ ] Afficher un calendrier des sessions d'entraînement.
* [ ] Trier les sessions par date croissante.
* [ ] Permettre la consultation des détails d'une session en cliquant dessus.
* [ ] Ajouter, modifier et supprimer des sessions d'entraînement.

#### Calendrier des événements du club
> En tant qu'utilisateur, je souhaite pouvoir consulter un calendrier des événements organisés par le club (fêtes, tournois, réunions, etc.) pour prendre part aux activités extra-sportives.

* [ ] Afficher un calendrier des événements du club.
* [ ] Trier les événements par date croissante.
* [ ] Permettre la consultation des détails d'un événement en cliquant dessus.
* [ ] Ajouter, modifier et supprimer des événements organisés par le club.

#### Fonctionnalités supplémentaires
> En tant qu'utilisateur, je souhaite avoir des fonctionnalités supplémentaires pour améliorer mon expérience utilisateur.

* [ ] Recevoir des notifications pour les événements à venir.
* [ ] Pouvoir filtrer les événements par catégorie (matchs, entraînements, événements du club).
* [ ] Exporter les événements du calendrier vers un calendrier personnel.

## Critères d'acceptation

1. **Consultation du calendrier des matchs :**
   - Le calendrier affiche toutes les dates, heures et lieux des matchs à venir.
   - Les matchs sont triés par date de manière croissante.
   - En cliquant sur un match, les détails de celui-ci sont consultables.

2. **Gestion des matchs :**
   - L'utilisateur peut ajouter, modifier et supprimer des matchs selon les besoins.
   - Les modifications apportées à un match sont reflétées correctement dans le calendrier.

3. **Consultation du calendrier des sessions d'entraînement :**
   - Le calendrier affiche tous les horaires et lieux des sessions d'entraînement à venir.
   - Les sessions d'entraînement sont triées par date de manière croissante.
   - En cliquant sur une session d'entraînement, les détails de celle-ci sont consultables.

4. **Gestion des sessions d'entraînement :**
   - L'utilisateur peut ajouter, modifier et supprimer des sessions d'entraînement selon les besoins.
   - Les modifications apportées à une session d'entraînement sont reflétées correctement dans le calendrier.

5. **Consultation du calendrier des événements du club :**
   - Le calendrier affiche tous les événements organisés par le club, tels que les fêtes, les tournois, les réunions, etc.
   - Les événements sont triés par date de manière croissante.
   - En cliquant sur un événement, les détails de celui-ci sont consultables.

6. **Gestion des événements du club :**
   - L'utilisateur peut ajouter, modifier et supprimer des événements organisés par le club selon les besoins.
   - Les modifications apportées à un événement sont reflétées correctement dans le calendrier.
