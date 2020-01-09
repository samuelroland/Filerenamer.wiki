# Utilisation>Configuration
Cette page explique toutes les options de configurations de Filerenamer.

Les options suivantes n'ont pas forcément besoin d'être toutes configurées et il n'y a pas d'ordre obligatoire. Cet ordre est présenté de la manière la plus logique de configuration.
## Introduction
- **Prérequis**: avoir l'application installée. ([releases](https://github.com/samuelroland/Filerenamer/releases) ou build manuel)
- Vous pouvez lancer Filerenamer (en double cliquant dessus) !

## Dictionnaire (pour les moins informatiques d'entre vous):
Répertoire de base: dossier dans le lequel Filerenamer va rechercher les fichiers de l'ensemble.

## Interface:
L'interface se découpe en 3 parties:
- Le choix des options
- La vérification des noms des cours
- La gestion des erreurs

## Déroulement pas à pas:

### Définir l'ensemble de fichier:
Pour sélectionner ces fichiers, prenez un répertoire de base en cliquant sur `Parcourir` puis en choisissant le dossier, ou en le tapant dans la zone de texte.

Dans ce répertoire, les options suivantes sont nécessaires pour trier les fichiers:

Chaque fichier sera passé en revue et si son nom:
- commence par
- contient
- se termine par (extension de fichier non comprise)
un bout de texte (`notes`, `IMG0`, `tableaux`) alors celui-ci sera renommé selon les options.


### Définir la structure des nouveaux noms:
Introduction: Un bout de texte qui se place au début du fichier.


Les séparateurs à choix:
- "-"
- "*"
- "_"
- "."
- " "
