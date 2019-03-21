# Génie logiciel: Laboratoire 2 (TDD implementation)

## Introduction
Le but de ce laboratoire est de lire le livre de Kent Beck jusqu'à la p. 75 et mettre en œuvre le code décrit dans le livre pas à pas, dans un IDE (IntelliJ dans notre cas). Le code est stocké sur ce dépôt privé et des commits sont effectués à chaque fois que des nouveaux tests passent.

## Choix d'implémentation
Pour plus de sûreté, nous avons décidé de créer une nouvelle branche à chaque nouveau chapitre. Ainsi, nous étions sûrs que nous avions toujours une version où les tests écrits précédemment passaient correctement. La branche est ensuite mergée avec master une fois les nouveaux tests fonctionnels, avant de passer au chapitre suivant (et donc à une nouvelle branche).

Nous avons également tagué chaque commit correspondant à la fin d'un chapitre avec une étiquette légère (visibles dans l'onglet "releases" de ce dépôt). Le nom du chapitre clos par un commit est également écrit sous forme de commentaire du commit en question (commentaire "manuel" sous GitHub).

La to-do list que l'auteur maintient dans son livre est traduite sous forme d'issues dans le dépôt. Ces issues sont closes avec les commits qui les résolvent. Il en reste 4 non-résolues dans ce dépôt, car elles n'ont pas été traitées par l'auteur dans son livre. Nous avons choisi de les laisser comme exemple.

## Diagrammes des classes
Nous avons établi un diagramme des classes à chaque fois qu'une/des classe(s) s'ajoutaient ou se supprimaient. Ces diagrammes de classes sont visibles dans les commentaires des commits correspondants. Voici les changements effectués:

### 1) Fin du chapitre Privacy
![UML 1](https://user-images.githubusercontent.com/23165717/54424201-aed9bf00-4712-11e9-93df-f3f0be2c425d.PNG)

Nous avions déjà créé une classe Money au préalable (non-demandé dans le livre, mais par souci de propreté, pour faire plus de sens avec la classe MoneyTest), mais elle est pour l'instant inutilisée et vide. La base de la classe Dollar est établie afin de passer les tests écrits dans MoneyTest.

### 2) Fin du chapitre Francy-ly Speaking
![UML 2](https://user-images.githubusercontent.com/23165717/54425237-1d1f8100-4715-11e9-939f-579239b991a6.PNG)

La classe Franc est ajoutée, identique à Dollar. Un test spécifique à la multiplication d'objets Francs est ajouté.

### 3) Classe Money complète
![UML 3](https://user-images.githubusercontent.com/23165717/54425928-da5ea880-4716-11e9-89a5-a77e54feea14.PNG)

De nouveaux tests apparaissent et la classe Money est complétée en conséquence avec les méthodes et attributs nécessaires. Les deux classes Dollar et Franc héritent de Money.

### 4) Fin du chapitre The Root of All Evil
![UML 4](https://user-images.githubusercontent.com/23165717/54426059-2f9aba00-4717-11e9-8a64-73e981191232.PNG)

Les classes Dollar et Franc sont supprimées car elles ne sont plus utiles. Des tests à présent inutiles sont aussi supprimés.

### 5) Fin du chapitre Addition, finally
![UML 5](https://user-images.githubusercontent.com/23165717/54426392-fadb3280-4717-11e9-9478-6791a9a38dfc.PNG)

Une interface Expression encore incomplète est ajoutée, qui servira pour les calculs. Une classe Bank est ajoutée. Un nouveau test d'addition apparaît.

### 6) Fin du chapitre Abstraction, finally
![UML 6](https://user-images.githubusercontent.com/23165717/54432444-7d202280-4729-11e9-83ea-aabbd45eddbc.PNG)

La classe Expression est complétée et la classe Sum, utile pour les additions, est créée. De nombreux tests apparaissent en conséquence.

## Conclusion
Pour conclure, ce laboratoire nous a été bénéfique sur deux objectifs d'apprentissage: nous savons maintenant bien maîtriser le workflow git et avons appris une nouvelle méthode de travail pour programmer. Au début, il n'était pas très facile de s'adapter à écrire du code qui ne compilait pas du tout, puis écrire du code "sale" juste pour que notre programme compile. Cependant, nous avons bien compris le concept de la méthode TDD et les nombreux avantages qu'elle offre.