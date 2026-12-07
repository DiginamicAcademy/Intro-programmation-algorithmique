# Syllabus : Introduction à la programmation et à l'algorithmique

## 1. Fiche signalétique

| Élément | Valeur |
|---|---|
| Intitulé | Introduction à la programmation et à l'algorithmique |
| Titre RNCP visé | RNCP37674 : Titre professionnel Développeur web et web mobile, niveau 5, délivré par le ministère du Travail et des Solidarités |
| Bloc visé | RNCP37674BC01 : Développer la partie front-end d'une application web ou web mobile sécurisée |
| Durée | 2 jours, soit 14 h |
| Mode de déroulement | Formation pouvant se dérouler en présentiel, en distanciel ou en mode mixte |
| Encadrement | Formation animée par un formateur ou une formatrice |
| Version du cours | v1.2.3 |
| Date du document | 7 décembre 2026 |

## 2. Public visé

Apprenants et apprenantes préparant le titre professionnel Développeur web et web mobile (RNCP37674), niveau 5, et visant le bloc BC01 "Développer la partie front-end d'une application web ou web mobile sécurisée".

Le module constitue une entrée en matière sur la pensée algorithmique et sur le JavaScript du navigateur. Aucune connaissance préalable en programmation n'est requise.

## 3. Prérequis

- Savoir écrire une page HTML simple : balises, attributs, `id`.
- Disposer d'un compte GitHub et de Git installé ; le cours Git et GitHub 101 fournit les bases : https://github.com/DiginamicAcademy/Git-GitHub-101.
- Utiliser un navigateur récent : Chrome, Edge ou Firefox.
- Avoir accès au Discord de la formation.
- Aucune connaissance en programmation n'est nécessaire.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de ce cours, l'apprenant ou l'apprenante saura :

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

Les chapitres 06 et 10 la mettent en œuvre : l'apprenant ou l'apprenante branche une fonction sur une page web (lire un champ, réagir à un clic, afficher un résultat), puis construit un jeu jouable dans une page, en séparant la logique du jeu de son affichage. Les autres objectifs du module, de l'algorithmique aux structures de données, fournissent le socle nécessaire à cette mise en œuvre.

## 5. Programme minuté sur deux journées

Chaque journée va de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Les horaires ci-dessous sont ceux d'une session animée par un formateur ou une formatrice ; les durées des séquences reprennent celles du support, les ajustements nécessaires à l'amplitude de la journée étant signalés.

### Jour 1 : De l'idée au programme

| Horaire | Séquence | Contenu |
|---|---|---|
| 09h00-09h30 | 01 Mise en route (30 min en session, 40 min dans le support) | Fork et clone du cours, méthode de travail, Discord et Nami, playground, lecture d'un test et d'un message d'erreur |
| 09h30-10h15 | 02 Qu'est-ce qu'un algorithme ? (45 min) | Recette de cuisine, entrées et sorties, quatre symboles du diagramme de flux, conventions du pseudo-code |
| 10h15-11h15 | 03 La séquence (1 h) | Instructions dans l'ordre, variables, quotient et reste, tableau de suivi |
| 11h15-12h30 | 04 Les conditions, première partie (1 h 15) | Booléens, ET, OU et NON, comparaisons, formes SI et SINON |
| 12h30-13h30 | Pause déjeuner | |
| 13h30-13h45 | 04 Les conditions, suite (15 min) | SINON SI, conditions imbriquées, valeurs limites |
| 13h45-15h30 | 05 Les boucles (1 h 45) | TANT QUE, POUR et RÉPÉTER, compteur et accumulateur, boucle infinie, boucles imbriquées |
| 15h30-17h00 | 06 Les fonctions (1 h 30) | Paramètres et return, afficher n'est pas retourner, portée, brancher une fonction sur une page web |

Le support annonce 40 min pour la séquence 01 ; la journée étant bornée à 17h00, la session en consacre 30, les 10 minutes restantes relevant de la préparation avant la session (fork et clone du cours).

### Jour 2 : Des algorithmes qui travaillent sur des données

| Horaire | Séquence | Contenu |
|---|---|---|
| 09h00-10h30 | 07 Algorithmes sur les tableaux (1 h 30) | Parcours et cinq patrons : accumulateur, meilleur jusqu'ici, compteur, drapeau, construction |
| 10h30-12h00 | 08 Trier et chercher (1 h 30) | Recherche linéaire et dichotomique, tris par sélection, à bulles et par insertion, sort() |
| 12h00-12h30 | 09 Récursivité et complexité, première partie (30 min) | Cas de base et appel récursif, pile d'appels |
| 12h30-13h30 | Pause déjeuner | |
| 13h30-14h15 | 09 Récursivité et complexité, suite (45 min) | Notations O(1), O(log n), O(n), O(n²) et comparaison du coût des algorithmes |
| 14h15-16h45 | 10 Mini-projet : le nombre mystère (2 h 30) | Jeu en trois versions, de l'analyse à la page web ; versions 1 et 2 obligatoires, version 3 en approfondissement ; dichotomie |
| 16h45-17h00 | Bilan et dépôt du journal (15 min) | Auto-évaluation, téléchargement du journal et dépôt dans l'outil d'évaluation en ligne |

### Annexes

| Annexe | Contenu |
|---|---|
| A : Aide-mémoire | Symboles, pseudo-code et JavaScript côte à côte, patrons, complexités |
| B : Déboguer seul | Méthode pour se débloquer, messages d'erreur courants et remèdes |

Les annexes A et B se consultent librement ; elles ne sont pas minutées.

## 6. Méthodes pédagogiques

- **Accompagnement par un formateur ou une formatrice** : la formation est animée par un formateur ou une formatrice, en présentiel, en distanciel ou en mode mixte. Le support est écrit pour une progression autonome ; l'accompagnement porte sur les questions, les blocages et les temps d'échange, sans exposé magistral.
- **Quatre temps par notion** : une image du quotidien, un diagramme de flux, du pseudo-code, puis du JavaScript.
- **Environ une cinquantaine d'exercices** répartis en trois niveaux (⭐, ⭐⭐, ⭐⭐⭐). Les niveaux ⭐ et ⭐⭐ forment le socle attendu ; le niveau ⭐⭐⭐ est un approfondissement.
- **Démarche par petits essais testés** : exécuter, tester, lire le message d'erreur, ouvrir les indices, puis consulter la correction en dernier recours et réécrire le code sans la regarder.
- **Aide à distance** : le Discord de la formation et Nami, l'IA du Discord, sont sollicités pour des indices et des explications, non pour des solutions toutes faites. La règle des 10 minutes invite à demander après dix minutes de recherche infructueuse.
- **Mini-projet mené par étapes testées**, de l'analyse à la page web.
- **Auto-évaluation** à la fin de chaque chapitre, avec les listes "Je sais…".

## 7. Moyens

- **Support écrit** : chapitres en Markdown dans un dépôt GitHub, récupérés par fork et clone, consultables hors connexion.
- **Playground** : page web livrée avec le cours et disponible en ligne à l'adresse https://diginamicacademy.github.io/Intro-programmation-algorithmique/playground/. Elle réunit un éditeur, une console, les entrées, les tests automatiques, un onglet Page, un éditeur de schémas et le journal. Aucune installation n'est requise et le travail est sauvegardé dans le navigateur.
- **Indices, corrigés et annexes** intégrés au support.
- **Discord de la formation et Nami** pour l'aide.
- **Outil d'évaluation en ligne (LMS)** pour le dépôt du journal.
- **Git et un navigateur récent** (Chrome, Edge ou Firefox) ; aucun autre logiciel n'est requis.
- **Mode de déroulement** : en présentiel, en distanciel ou en mode mixte, le support et le playground restent les mêmes ; le formateur ou la formatrice intervient sur place ou à distance selon le mode retenu.

## 8. Modalités d'évaluation

- **Évaluation formative continue** : à chaque exercice, les tests automatiques du playground indiquent si le code est juste et, sinon, ce qui ne va pas. Les indices, puis les corrigés du support, accompagnent la progression.
- **Auto-évaluation** : à la fin de chaque chapitre, les listes "Je sais…" sont cochées dans le playground.
- **Dépôt final** : le soir du deuxième jour, l'apprenant ou l'apprenante télécharge le **journal** du playground et le dépose dans l'outil d'évaluation en ligne (LMS), dans le devoir prévu. Le journal contient, pour chaque exercice, les tentatives de code, le résultat des tests, les indices ouverts, les réponses et les schémas, le tout horodaté, ainsi que l'auto-évaluation. Il reprend les deux journées et porte une signature : toute modification après coup est détectée. C'est le seul dépôt de la formation.
- **Mini-projet** : les versions 1 et 2 du jeu sont obligatoires et réalisées dans le playground ; la version 3 est un approfondissement. Le travail est consigné dans le journal.

L'évaluation certificative du bloc relève du certificateur ; le module organise le suivi formatif décrit ci-dessus.

## 9. Accessibilité

Le support est constitué de pages Markdown consultables dans un navigateur récent, en ligne ou hors connexion depuis une copie locale du cours. Le playground s'exécute dans le navigateur, sans installation, et propose un thème clair, sombre ou automatique. Les chapitres combinent texte, exemples de code, schémas et captures d'écran annotées.

La formation peut se dérouler en présentiel, en distanciel ou en mode mixte. Dans tous les cas, le support reste consultable en ligne et hors connexion, et le playground s'exécute dans le navigateur sans installation.

## 10. Ressources

Le cours est publié à l'adresse https://github.com/DiginamicAcademy/Intro-programmation-algorithmique. Le playground est disponible en ligne à l'adresse https://diginamicacademy.github.io/Intro-programmation-algorithmique/playground/. Les ressources ci-dessous sont celles du support.

**Playground.** C'est la page web livrée avec le cours où les exercices sont écrits, exécutés et testés. Portée : il sert de support à tous les objectifs, en particulier 2 à 8, et fournit les tests automatiques et le journal utilisés pour l'évaluation formative.

**Chapitre 01 : Mise en route.** Il explique comment forker et cloner le cours, comment travailler seul, demander de l'aide sur le Discord ou à Nami, ouvrir le playground, lancer les tests, lire un message d'erreur et télécharger le journal. Portée : il installe les conditions de travail et contribue à l'objectif 8, "Tester son code, et se débloquer seul face à une erreur", en apprenant à lire un test et une erreur ; il rend aussi possible la mise en œuvre des objectifs 2 à 7 dans le playground.

**Chapitre 02 : Qu'est-ce qu'un algorithme ?** Il définit l'algorithme, ses entrées et ses sorties, le diagramme de flux et le pseudo-code, puis fait passer de l'un à l'autre. Portée : il contribue à l'objectif 1, "Expliquer ce qu'est un algorithme, et le représenter par un diagramme de flux et par un pseudo-code", en fournissant les quatre symboles du diagramme et les conventions d'écriture du pseudo-code.

**Chapitre 03 : La séquence.** Il traite des instructions exécutées dans l'ordre, des variables, du quotient et du reste, du tableau de suivi et de la traduction en JavaScript. Portée : il contribue à l'objectif 2, "Écrire en JavaScript des programmes qui enchaînent des instructions, prennent des décisions et répètent des actions", pour la partie "enchaînent des instructions".

**Chapitre 04 : Les conditions.** Il présente les booléens, les comparaisons, les opérateurs ET, OU et NON, les formes SI, SINON SI et SINON, et le choix des valeurs limites. Portée : il contribue à l'objectif 2, pour la partie "prennent des décisions", et à l'objectif 8, "Tester son code, et se débloquer seul face à une erreur", par la sélection des cas à tester, frontières comprises.

**Chapitre 05 : Les boucles.** Il présente TANT QUE, POUR et RÉPÉTER, le compteur, l'accumulateur, la boucle infinie et les boucles imbriquées, puis leur traduction en while, for et do while. Portée : il contribue à l'objectif 2, pour la partie "répètent des actions", et à l'objectif 8, en apprenant à vérifier qu'une boucle s'arrête et à repérer une boucle infinie.

**Chapitre 06 : Les fonctions.** Il montre comment découper un problème en fonctions, écrire des paramètres et un return, distinguer afficher et retourner, et brancher une fonction sur une page web. Portée : il contribue à l'objectif 3, "Découper un problème en fonctions qui reçoivent des paramètres et retournent un résultat", et à l'objectif 7, "Brancher son code sur une page web : lire un champ, réagir à un clic, afficher un résultat" ; c'est le chapitre qui met le plus directement en œuvre la compétence du bloc BC01.

**Chapitre 07 : Algorithmes sur les tableaux.** Il traite du parcours d'un tableau et des cinq patrons classiques : accumulateur, meilleur jusqu'ici, compteur, drapeau et construction. Portée : il contribue à l'objectif 4, "Traiter des tableaux avec les algorithmes classiques : somme, maximum, comptage, recherche, filtrage", en faisant écrire chaque patron sous forme de fonction.

**Chapitre 08 : Trier et chercher.** Il présente la recherche linéaire, la recherche dichotomique, les tris par sélection, à bulles et par insertion, le comptage des opérations et l'usage correct de sort(). Portée : il contribue à l'objectif 5, "Trier un tableau, y chercher efficacement, et comparer le coût de deux algorithmes", en comparant notamment la recherche linéaire et la dichotomie.

**Chapitre 09 : Récursivité et complexité.** Il explique les fonctions récursives, le cas de base, l'appel récursif, la pile d'appels et les familles de complexité O(1), O(log n), O(n) et O(n²). Portée : il contribue à l'objectif 6, "Écrire une fonction récursive simple", et à l'objectif 5, pour la comparaison du coût des algorithmes.

**Chapitre 10, Mini-projet : le nombre mystère (TP).** Le travail pratique construit un jeu jouable dans une page web en trois versions : le jeu, puis l'historique, la nouvelle partie et le meilleur score, enfin l'ordinateur qui devine par dichotomie. Portée : il mobilise les objectifs 2, 3, 4, 7 et 8 dans un projet mené par étapes testées, et l'objectif 5 par la stratégie de dichotomie de la version 3.

**Annexe A : Aide-mémoire.** Elle rassemble en tableaux les images du cours, les symboles du diagramme de flux, le pseudo-code et le JavaScript côte à côte, les patrons, les algorithmes de recherche et de tri, et les complexités. Portée : elle sert de référence à l'ensemble des objectifs, en particulier 1, 3, 4 et 5.

**Annexe B : Déboguer seul.** Elle donne une méthode en cinq temps pour trouver un bug, les messages d'erreur les plus fréquents et leur remède, et une façon de demander de l'aide efficacement. Portée : elle contribue à l'objectif 8, "Tester son code, et se débloquer seul face à une erreur".

**Journal du playground et tests automatiques.** Le journal rassemble les tentatives, les résultats des tests, les indices ouverts, les réponses, les schémas et l'auto-évaluation ; les tests automatiques vérifient chaque exercice. Portée : ils servent à l'évaluation formative et au dépôt final décrits dans les modalités d'évaluation.

## 11. Mise à jour

Document mis à jour le 7 décembre 2026, d'après la version v1.2.3 du cours public Intro-programmation-algorithmique. Référentiel RNCP consulté le 7 décembre 2026 : RNCP37674 (https://www.francecompetences.fr/recherche/rncp/37674/).
