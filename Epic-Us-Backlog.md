# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

_[La descriptions des différents types d'utilisateurs de l'application, par exemple :
]_
* Administrateur : [Explication du métier]

* Client connecté : [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

* Secrétaire: [Description des spécificités de cet utilisateur, de ses besoins spécifiques et de ses droits d'accès]

# 2. EPICs
## Gestionnaire de joueurs
### Informations
Rédiger par : Ciamala Kombe Greg

Rajouter le : 22/02/2024

### Description
Le client aimerait avoir un outil pour facilité la gestion des joueurs (et autres) du club, on parle ici par exemple d'un accès à toutes informations qui aurait une importance pour le club. On doit pouvoir modifier, afficher et planifier les cadres lié aux joueurs ainsi qu'attribuer des status en fonction des circonstances.

***

_Chaque étudiant décrit ici un EPIC, avec les maquettes associées, pour bien comprendre globalement l'application. La liste des fonctionnalités ("User Stories) des Epic est listée. (Le détail n'est pas obligatoire dans un premier temps.)_

# 3. User Stories

## Gestionnaire de joueurs
`Tableau d'affichage`
> En tant que client, j'aimerai pouvoir afficher dans un tableau la liste des joueurs du club, l'entraineur ainsi que leurs status afin de pouvoir rapidement m'informer sur eux.

```
1. Afficher un tableaux avec la liste des joueurs + entraineur.
2. Trier le tableau sur chaque colonnes
3. Pouvoir interagir (clique) avec les profils
```

`Informations visé d'un joueur`
> En tant que client, j'aimerai pouvoir afficher toutes les informations lié aux joueurs en cliquant sur son profil dans la liste d'affichage afin de pouvoir analysé ses données plus en profondeurs.

```
1. Afficher des informations physiologiques
2. Afficher différentes statistiques lié aux postes, prestations,...
3. Afficher statistiques sur plusieurs formes (texte, graphe, etc.)
4. Pouvoir filtrer les statistiques (sur une période, dans quel championnat, etc.)
5. Afficher les données général du joueurs (Adresse, téléphone, mail, nationalité, etc.)
```

`Tests physiologiques`
> En tant que client, j'aimerai pouvoir rajouter des joueurs aux gestionnaires via à des tests physiologiques.

```
1. Lancer des tests physiologiques
2. Rajouter les informations général du joueur qui passe les tests
3. Mécanisme pour tester les capacités physiques du joueurs
4. Pouvoir indiquer des données supplémentaire sur les demandes du joueurs (salaires, postes de jeu, Régime alimentaire, etc.)
```

`Tableau d'attente`
> En tant que client, j'aimerai avoir sur le côté, un tableau similaire avec l'affichage mais ce dernier ne sert qu'à retirer ou accepter les joueurs ayant passer les tests physiologiques.

```
1. Afficher la liste des joueurs ayant passer les tests physiologiques (voir US ci-dessus)
2. Pouvoir refuser les tests et retirer le passage du joueur de la liste
3. Pouvoir accepter les tests et ainsi rajouter le joueur à la liste d'affichage principale
```

`Informations à modifier`
> En tant que client, j'aimerai pouvoir modifié les données lié aux joueurs (et autres si nécessaires).

```
1. Modifier toutes informations physiologique (âge, poids, tailles, etc.)
2. Modifier toutes informations statistiques (Buts par match, passes total, nombre de match joué, postes, etc.)
3. Pouvoir retirer un joueur de la liste d'affichage (Remit dans attente ou effacer complètement)
4. Modifier le status du joueur (voir les status ci-dessous)
5. Un système de confirmation pour toute actions (modifications ou suppressions)
```

|Status|Description|
|:-----|:---------:|
|Disponible|Prêt à jouer les matchs|
|Indisponible|Aucune interactions possible pour le moments|
|Blessé|Blessures présentes, restrictions sur les matchs pouvant être jouer en fonction du type de blessure|
|Révision|Tests nécessaires ou en cours, on peut le définir comme disponible si nécessaire|
|En prêt|Joueur non-présent dans le cadre du club pour le moment|

***

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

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


### 4. INFOS TECHNIQUES et LIENS

### (5. LISTE TACHES TECHNIQUES [si petites US, sinon diviser avec d'autres issues] )

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté