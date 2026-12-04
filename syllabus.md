# Syllabus : Introduction à la programmation et à l'algorithmique

## 1. Fiche signalétique

| Élément | Valeur |
|---|---|
| Intitulé | Introduction à la programmation et à l'algorithmique |
| Titre RNCP visé | RNCP37674 : Titre professionnel Développeur web et web mobile |
| Bloc visé | RNCP37674BC01 : Développer la partie front-end d'une application web ou web mobile sécurisée |
| Durée | 2 jours, soit 14 h ; programme minuté : 13 h 55 |
| Modalité | Autoformation guidée, sans formateur |
| Version du cours | v1.2.1 |
| Date du document | 4 décembre 2026 |

## 2. Public visé

Apprenant·e·s préparant le titre professionnel Développeur web et web mobile (RNCP37674) et visant le bloc BC01 "Développer la partie front-end d'une application web ou web mobile sécurisée".

Le module constitue une entrée en matière sur la pensée algorithmique et le JavaScript du navigateur. Aucune connaissance préalable en programmation n'est requise.

## 3. Prérequis

- Savoir écrire une page HTML simple : balises, attributs, `id`.
- Disposer d'un compte GitHub et de Git installé ; le cours [Git et GitHub 101](https://github.com/DiginamicAcademy/Git-GitHub-101) fournit les bases.
- Utiliser un navigateur récent : Chrome, Edge ou Firefox.
- Avoir accès au Discord de la formation.
- Aucune connaissance en programmation n'est nécessaire.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de ce cours, l'apprenant·e saura :

1. Expliquer ce qu'est un algorithme, et le représenter par un diagramme de flux et par un pseudo-code.
2. Écrire en JavaScript des programmes qui enchaînent des instructions, prennent des décisions et répètent des actions.
3. Découper un problème en fonctions qui reçoivent des paramètres et retournent un résultat.
4. Traiter des tableaux avec les algorithmes classiques : somme, maximum, comptage, recherche, filtrage.
5. Trier un tableau, y chercher efficacement, et comparer le coût de deux algorithmes.
6. Écrire une fonction récursive simple.
7. Brancher son code sur une page web : lire un champ, réagir à un clic, afficher un résultat.
8. Tester son code, et se débloquer seul face à une erreur.

### Contribution au bloc BC01

Le module travaille la compétence suivante du bloc BC01 :

- **Développer la partie dynamique des interfaces utilisateur web ou web mobile.**

Les chapitres 06 et 10 la mettent en œuvre : l'apprenant·e branche une fonction sur une page web (lire un champ, réagir à un clic, afficher un résultat), puis construit un jeu jouable dans une page, en séparant la logique du jeu de son affichage. Les autres objectifs du module, de l'algorithmique aux structures de données, fournissent le socle nécessaire à cette mise en œuvre.

## 5. Programme minuté sur deux journées

Les durées sont indicatives : chaque apprenant·e avance à son rythme.

### Jour 1 : De l'idée au programme

| # | Séquence | Durée | Contenu |
|---|---|---|---|
| 01 | Mise en route | 40 min | Fork et clone du cours, méthode de travail, Discord et Nami, playground, lecture d'un test et d'un message d'erreur |
| 02 | Qu'est-ce qu'un algorithme ? | 45 min | Recette de cuisine, entrées et sorties, quatre symboles du diagramme de flux, conventions du pseudo-code |
| 03 | La séquence | 1 h | Instructions dans l'ordre, variables, quotient et reste, tableau de suivi |
| 04 | Les conditions | 1 h 30 | Booléens, ET / OU / NON, `if` / `else if` / `else`, valeurs limites |
| 05 | Les boucles | 1 h 45 | `while`, `for`, `do … while`, compteur et accumulateur, boucle infinie, boucles imbriquées |
| 06 | Les fonctions | 1 h 30 | Paramètres et `return`, afficher n'est pas retourner, portée, brancher une fonction sur une page web |

**Total du jour 1 : 7 h 10.**

### Jour 2 : Des algorithmes qui travaillent sur des données

| # | Séquence | Durée | Contenu |
|---|---|---|---|
| 07 | Algorithmes sur les tableaux | 1 h 30 | Parcours et cinq patrons : accumulateur, meilleur jusqu'ici, compteur, drapeau, construction |
| 08 | Trier et chercher | 1 h 30 | Recherche linéaire et dichotomique, tris par sélection, à bulles et par insertion, `sort()` |
| 09 | Récursivité et complexité | 1 h 15 | Cas de base et appel récursif, pile d'appels, O(1), O(log n), O(n), O(n²) |
| 10 | Mini-projet : le nombre mystère | 2 h 30 | Jeu en trois versions, de l'analyse à la page web ; versions 1 et 2 obligatoires, version 3 en approfondissement ; dichotomie |

**Total du jour 2 : 6 h 45.**

### Annexes

| # | Annexe | Contenu |
|---|---|---|
| A | Aide-mémoire | Symboles, pseudo-code et JavaScript côte à côte, patrons, complexités |
| B | Déboguer seul | Méthode pour se débloquer, messages d'erreur courants et remèdes |

Les annexes se consultent librement ; elles ne sont pas minutées.

**Total du programme : 13 h 55 pour 2 jours (14 h).**

## 6. Méthodes pédagogiques

- **Autoformation guidée, sans formateur ni exposé** : tout est écrit, des explications aux exercices, indices et corrections.
- **Quatre temps par notion** : une image du quotidien, un diagramme de flux, du pseudo-code, puis du JavaScript.
- **Environ une cinquantaine d'exercices** répartis en trois niveaux (⭐, ⭐⭐, ⭐⭐⭐). Les niveaux ⭐ et ⭐⭐ forment le socle attendu ; le niveau ⭐⭐⭐ est un approfondissement.
- **Démarche par petits essais testés** : exécuter, tester, lire le message d'erreur, ouvrir les indices, puis consulter la correction en dernier recours et réécrire le code sans la regarder.
- **Aide à distance** : le Discord de la formation et Nami, l'IA du Discord, sont sollicités pour des indices et des explications, non pour des solutions toutes faites. La règle des 10 minutes invite à demander après dix minutes de recherche infructueuse.
- **Mini-projet mené par étapes testées**, de l'analyse à la page web.
- **Auto-évaluation** à la fin de chaque chapitre, avec les listes "Je sais…".

## 7. Moyens

- **Support écrit** : chapitres en Markdown dans un dépôt GitHub, récupérés par fork et clone, consultables hors connexion.
- **Playground** : page web livrée avec le cours et disponible en ligne. Elle réunit un éditeur, une console, les entrées, les tests automatiques, un onglet Page, un éditeur de schémas et le journal. Aucune installation n'est requise et le travail est sauvegardé dans le navigateur.
- **Indices, corrigés et annexes** intégrés au support.
- **Discord de la formation et Nami** pour l'aide.
- **Moodle** pour le dépôt du journal.
- **Git et un navigateur récent** (Chrome, Edge ou Firefox) ; aucun autre logiciel n'est requis.

## 8. Modalités d'évaluation

- **Évaluation formative continue** : à chaque exercice, les tests automatiques du playground indiquent si le code est juste et, sinon, ce qui ne va pas. Les indices, puis les corrigés du support, accompagnent la progression.
- **Auto-évaluation** : à la fin de chaque chapitre, les listes "Je sais…" sont cochées dans le playground.
- **Dépôt final** : le soir du deuxième jour, l'apprenant·e télécharge le **journal** du playground et le dépose sur Moodle, dans le devoir prévu. Le journal contient, pour chaque exercice, les tentatives de code, le résultat des tests, les indices ouverts, les réponses et les schémas, le tout horodaté, ainsi que l'auto-évaluation. Il reprend les deux journées et porte une signature : toute modification après coup est détectée. C'est le seul dépôt de la formation.
- **Mini-projet** : les versions 1 et 2 du jeu sont obligatoires et réalisées dans le playground ; la version 3 est un approfondissement. Le travail est consigné dans le journal.

## 9. Accessibilité

Le support est constitué de pages Markdown consultables dans un navigateur récent, en ligne ou hors connexion depuis une copie locale du cours. Le playground s'exécute dans le navigateur, sans installation, et propose un thème clair, sombre ou automatique. Les chapitres combinent texte, exemples de code, schémas et captures d'écran annotées.

## 10. Ressources

- **Cours** : [github.com/DiginamicAcademy/Intro-programmation-algorithmique](https://github.com/DiginamicAcademy/Intro-programmation-algorithmique)
- **Playground en ligne** : [diginamicacademy.github.io/Intro-programmation-algorithmique/playground](https://diginamicacademy.github.io/Intro-programmation-algorithmique/playground/)
- **Cours Git et GitHub 101** : [github.com/DiginamicAcademy/Git-GitHub-101](https://github.com/DiginamicAcademy/Git-GitHub-101)
- **Cours Concepts généraux en programmation** : [github.com/DiginamicAcademy/Principes-generaux-en-programmation](https://github.com/DiginamicAcademy/Principes-generaux-en-programmation)
- **Aide** : Discord de la formation et Nami
- **Dépôt du journal** : Moodle
- **Annexes A et B** : aide-mémoire et méthode de débogage, dans le support du cours

## 11. Mise à jour

Document mis à jour le 4 décembre 2026, d'après la version v1.2.1 du cours public [Intro-programmation-algorithmique](https://github.com/DiginamicAcademy/Intro-programmation-algorithmique). Référentiel RNCP consulté le 4 décembre 2026 : [RNCP37674](https://www.francecompetences.fr/recherche/rncp/37674/).
