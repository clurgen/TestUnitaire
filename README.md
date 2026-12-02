# TestUnitaire — tests unitaires d'un code EAN-13 (C#)

> TP de BTS SIO : valider une classe de calcul de code-barres EAN-13 avec l'outil de tests unitaires de Visual Studio.

![C#](https://img.shields.io/badge/C%23-MSTest-239120?logo=csharp&logoColor=white)

## Contexte

Travail pratique de **BTS SIO** (avril 2019).

## Contenu

- `Ean13` : classe qui reçoit les 12 premiers chiffres d'un code et contrôle leur validité (longueur, chiffres de 0 à 9), avec levée d'exceptions explicites ; calcul de la clé de contrôle. [À COMPLÉTER : méthodes exactes à confirmer dans `Ean13.cs`]
- `Ean13Test`, `ProgramTest` : tests générés avec l'assistant de Visual Studio puis complétés.
- Capture de l'assistant de tests dans le dépôt.

## Intérêt

On teste le résultat des méthodes sans écrire de `Main` et on obtient un historique des exécutions.

## Lancement

Visual Studio → Explorateur de tests → Exécuter tout. [À COMPLÉTER : fichier solution absent du dépôt]

## Ce que ce projet m'a appris

- Écrire des tests unitaires, couvrir les cas limites (entrées invalides) et lire un rapport de tests : une pratique que j'applique ensuite en entreprise.

## Pistes d'amélioration

- Constructeur de `Ean13` : la première boucle de copie est écrasée par une seconde allocation (code redondant à nettoyer).
- Ajouter des tests paramétrés (jeux de valeurs), une intégration continue.
- Dépôt pédagogique : candidat à l'**archivage**.
