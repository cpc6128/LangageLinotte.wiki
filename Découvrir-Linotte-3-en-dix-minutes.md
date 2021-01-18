# Dix minutes pour découvrir les bases


### Remarques

- Ce document présente rapidement quelques fonctionnalités du langage Linotte.
- Ce n'est pas un tutoriel pour apprendre à programmer.

### Prérequis

- Avoir installé l'Atelier Linotte :
http://langagelinotte.free.fr/wordpress

## Présentation

Linotte est un langage de programmation très simple à prendre en main. Ces principales caractéristiques sont :

- programmation impérative (pour les débutants)
- programmation fonctionnelle (pour la programmation d'algorithmes)
- programmation orientée objet
- programmation orientée prototype
- programmation graphique et événementielle
- programmation web dynamique

## Des applications puissantes

Malgré sa simplicité apparente, le langage peut produire des programmes complexes.

## Premier pas

```java
affiche "Bonjour !"
```

En 1 ligne, nous avons écrit un premier programme qui peut être directement exécuté dans l'atelier Linotte.

## Exemple avec une variable

La notion de variables en Linotte s'exprime à travers la notion d'acteurs. Un acteur est caractérisé par un nom, un rôle (un type) et une valeur.

```java
prénom est un texte valant "Nicolas"
affiche "Bonjour, " + prénom
```
Cet exemple créé l'acteur prénom typé texte et contiendra la valeur "Nicolas".
Si vous l'essayez dans l'Atelier, vous obtiendrez à l'affichage :
`Bonjour, Nicolas`

## Des types simples

Le langage propose seulement 5 types qui sont :
texte, nombre, drapeau, casier, espèce

Nous verrons à travers les exemples comment les utiliser.

## Interaction avec l'utilisateur

Le verbe Demander interroge l'utilisateur :

```java
prénom est un texte
affiche "Quel est ton prénom ?"
demande prénom
affiche "Bonjour, " + prénom
```

Le verbe Questionner peut être également utilisé :

```java
prénom est un texte
questionne prénom sur "Quel est ton prénom ?"
affiche "Bonjour, " + prénom
```

## Fonctions mathématiques

Les fonctions disponibles sont :
- Carré d'un nombre : `carré x`
- Cosinus : `cos x`
- Sinus : `sin x`
- Fonction exponentielle : `exp x`
- Logarithme décimal: `log x`
- Logarithme naturel: `logn x`
- Valeur absolue : `abs x`
- Racine carrée : `racine x`
- Arrondi : `arrondi x`
- Cube d'un nombre : `cube x`
- Puissance : `x puiss n`
- Modulo : `x mod n`
- Et logique : `x et n`
- Ou logique : `x ou n`
- Xou logique : `x xou n`
- Tangente : `tan x`
- Arc cosinus : `acos x`
- Arc sin : `asin x`
- Arc tangente : `atan x`
- Hasard : `hasard x`

Exemple simple :

```java
affiche carré 4
affiche 2 puiss 4
affiche vrai ou faux
affiche (2 puiss 23 + 5 * 6 - 1) / 3
```

Exemple plus complexe :

```java
durée est un nombre
e est un nombre
demande e
tant que e != 1
	durée prend durée + 1
	si (e mod 2) = 0, e prend e / 2
	sinon e prend e * 3 + 1
ferme
affiche durée
```

## Les conditions

Le langage propose les conditions suivantes :
- `si 1 = 1 affiche "vrai"`
- `si 1 != 1 affiche "faux"`
- `si 2 > 1 affiche "vrai"`
- `si 1 < 2 affiche "vrai"`
- `si 1 >= 1 affiche "vrai"`
- `si 2 <= 2 affiche "vrai"`
- `si ?.collision(?) affiche "vrai"` (à utiliser avec des objets graphiques)
- `si vrai affiche "vrai"`
- `si "a" contient "banane" affiche "vrai"`

Les conditions peuvent s'utiliser simplement sur une ligne :

```java
si (2 * 2) = (2 + 2) affiche "j'ai raison !"
si (3 * 3) > (3 + 3) affiche "j'ai encore raison !"
```

On peut utiliser les blocs :

```java
si (1 * 1) != (1 * 1)
	affiche "j'ai dit :"
	attends 500 millisecondes
	affiche "tu as tort !"
ferme
```

La clause Sinon peut également être utilisée :

```java
si (1 * 1) != (1 * 1)
	affiche "j'ai dit :"
	attends 500 millisecondes
	affiche "tu as tort !"
ferme
sinon
	affiche "j'ai dit :"
	attends 500 millisecondes
	affiche "j'ai toujours raison !"
ferme
```

## Les fonctions et paramètres

Il est parfois utile de découper un programme en plusieurs fonctions :

```java
// Exemple inspiré du manuel utilisateur du CPC 6128 (page 32)
efface tableau
affiche dame("")
affiche "Noire dans le gris du soir,"
affiche dame("")
affiche "Grise dans le noir. 
"
affiche nuage(",")
affiche "Il fait noir comme dans un four,"
affiche nuage(".")
affiche "Tiens le petit jour. 
"
affiche dame(",")
affiche "Rose dans les rayons bleus,"
affiche dame(" :")
affiche "Debout, paresseux. 

Paul Verlaine."

dame : suffix
	retourne "Dame souris trotte" + suffix

nuage : suffix
	retourne "Un nuage passe" + suffix
```

* Les blocs

Les blocs sont des structures internes à une fonction. On peut les utiliser dans des conditions ou les boucles.
Un bloc termine avec le verbe _fermer_.

```java
capitale est un texte
tant que capitale != "Paris"
	affiche "Quelle est la capitale de la France ?"
	demande capitale
ferme
affiche "Bravo, tu es trop fort !"
```


## La récursivité

Implémenter des algorithmes récursifs en Linotte est possible. Le meilleur exemple... la suite de Fibonacci :

```java
n est un nombre
affiche "Entrez un nombre :"
demande n
affiche fibo(n)

fibo : n
	si n < 2 retourne n
	sinon retourne fibo(n-1) + fibo(n-2)
```

## Les boucles

Les boucles, briques essentielles lors de l'élaboration d'algorithme sont présentes sous différentes formes dans le langage Linotte.

La forme la plus usuelle est "pour n de a à b ... " :

```java
notes est un casier de nombres
prénoms est un casier de textes valant "Pierre", "Jacques", "Hugo"
b est un nombre
pour b de 0 à 2
	ajoute question( prénoms{b} ) dans notes
ferme
pour b de 0 à 2
	affiche "La note de " + prénoms{b} + " est " + notes{b}
ferme

question : prénom
	valeur est un nombre
	affiche "Quelle est la note de " + prénom + " ?"
	demande valeur
	retourne valeur
```

La forme "tant que condition ... " est également disponible :

```java
notes est un casier de nombres
prénoms est un casier de textes valant "Pierre", "Jacques", "Hugo"
b est un nombre
tant que b < 3
	ajoute question( prénoms{b} ) dans notes
	b prend b + 1
ferme
tant que b > 0
	b prend b - 1
	affiche "La note de " + prénoms{b} + " est " + notes{b}
ferme

question : prénom
	valeur est un nombre
	affiche "Quelle est la note de " + prénom + " ?"
	demande valeur
	retourne valeur
```

## Un peu de sucre ?

Quelques raccourcis très utiles sont proposés.

- Raccourci pour le verbe Afficher :

```java
"Bonjour" !
```

- Raccourci pour le verbe Demander :

```java
prénom est un texte
prénom ?
"Bonjour, " + prénom !
```

- Raccourci pour le verbe Prendre :

```java
prénom est un texte
prénom prend "Jules"
prénom = "Jules"
```

- Interpolation de chaîne :

```java
prénom est un texte valant "Amandine"
affiche "Bonjour, ${prénom} !"
```

- Regrouper plusieurs actions identiques en une ligne :

Au lieu d'écrire :

```java
prénom est un texte
nom est un texte
demande prénom
demande nom
affiche "Je vous présente : "
affiche prénom
affiche nom
```

L'utilisation de l'esperluette compacte le livre ainsi :

```java
prénom & nom est un texte
demande prénom & nom
affiche "Je vous présente : " & prénom & nom
```

- Regrouper plusieurs actions différentes en une ligne :

```java
prénom & nom est un texte
demande prénom ; affiche prénom
demande nom ; affiche nom
```

- Syntaxe simplifiée pour écrire des casiers :

Forme normale :

```java
animaux est un casier de textes valant "Koala", "Panda", "Kangourou"
pour chaque animaux affiche joker
```

Et la forme simplifiée :

```java
pour chaque {"Koala", "Panda", "Kangourou"} affiche joker
```

Le joker est un acteur particulier car celui-ci est alimenté par Linotte dés que l'on utilise la forme simple des boucles : "pour chaque X ".
Dans cet exemple, à chaque itération, il prend une valeur successive du casier "animaux".

- Inférence de types :
L'interprète Linotte détermine automatique le rôle d'un acteur s'il n'est pas précisé.

```java
prénom valant "Amandine" // nous avons supprimé "est un texte"
âge valant 1 
affiche "Bonjour, ${prénom} a ${âge*12} mois !"
```

## Attraper les erreurs

Nous sommes tous un peu des têtes de linotte... Une erreur est vite arrivée dans l'élaboration d'un algorithme. Pour s'en protéger, et surtout, pour mieux comprendre l'origine du problème, on entoure son algorithme du bloc Essayer. Celui-ci permet au développeur de procéder à son l'analyse et à sa correction :

```java
/* Algorithme farfelu */
valeur est un nombre valant 10
essaie
	tant que valeur > 0
		valeur temporaire est un nombre valant valeur - 1
		si (valeur / valeur temporaire) > 0
			affiche "Je peux continuer"
			valeur prend valeur - 1
		ferme
		sinon valeur prend valeur - 2
	ferme
ferme
sinon affiche "Pfff, une erreur dans ton algorithme lorsque valeur=" + valeur

```

Et si l'erreur est vraiment insaisissable, utilisons les grands moyens : le débogage.

```java
/* Algorithme farfelu */
débogue
valeur est un nombre valant 10
tant que valeur > 0
	valeur temporaire est un nombre valant valeur - 1
	si (valeur / valeur temporaire) > 0
		affiche "Je peux continuer"
		valeur prend valeur - 1
	ferme
	sinon valeur prend valeur - 2
ferme
```

On avance dans l'algorithme en cliquant sur le bouton "Pas à pas" de l'Atelier.

## Parallélisation des traitements

Linotte est une tête bien faite ! Ce n'est pas une tâche mais plusieurs qu'elle est capable de traiter en même temps !
Pas besoin de longues explications car c'est très simple à mettre en place.
Au lieu d'utiliser le verbe Parcourir, on utilise le verbe Appeler :

```java
pour chaque {7, 1, 3, 2, 5, 6, 4, 0, 3} appelle sleep avec joker
observe sleep

sleep : élément
	attends élément secondes
	affiche élément
	reviens
```

Le verbe Observer attend que toutes les tâches "sleep" soient terminées.
