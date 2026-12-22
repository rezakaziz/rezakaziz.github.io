---
title: "Les problèmes d’hier sont aussi ceux d’aujourd’hui : enseigner la programmation à l’ère de l’intelligence artificielle"
date: 2026-12-22
Description: "Pourquoi continuer à enseigner la programmation et le génie logiciel à l’ère des LLM ? De la pensée algorithmique à la qualité logicielle et à l’économie des tokens, cet article explore les enjeux de correction, de maintenabilité, de LLM-as-a-Judge, de contamination des données et d’évolution des pratiques pédagogiques."
Tags:
  [
    "genai",
    "llm",
    "programming",
    "software-engineering",
    "software-quality",
    "token-economy",
    "computer-science-education",
    "llm-as-a-judge",
    "data-contamination",
  ]
Categories: ["Software Engineering", "Artificial Intelligence", "Education"]
DisableComments: false
---

_De la pensée algorithmique à la qualité logicielle et à l’économie des tokens._

À la suite de la journée thématique de la Société informatique de France (SIF), organisée le 2 décembre 2026 et intitulée [« Enseigner la programmation à l’ère de l’IA : quels apprentissages, quelles pratiques ? »](https://www.socinfo.fr/?agenda=journee-enseignement-2026), il me semble pertinent de prolonger la réflexion sur la place de la programmation et du génie logiciel dans nos formations à l’heure de l’intelligence artificielle générative.

Je souhaite aborder cette question sous un angle complémentaire : celui de la persistance des problèmes historiques de l’informatique et de l’émergence de nouvelles contraintes économiques liées à l’utilisation des grands modèles de langage, notamment l’économie des tokens.

L’émergence des outils capables de générer, de corriger et de modifier du code pourrait laisser penser que certaines compétences traditionnellement enseignées en informatique perdent progressivement de leur importance.

Pourquoi apprendre à programmer lorsque des machines sont capables de produire du code à partir d’instructions en langage naturel ? Pourquoi enseigner l’algorithmique lorsque ces mêmes machines peuvent concevoir des algorithmes ? Pourquoi continuer à enseigner les bonnes pratiques du génie logiciel lorsque l’intelligence artificielle peut elle-même intervenir sur l’architecture des logiciels ?

Pourtant, les problèmes auxquels nous sommes confrontés aujourd’hui ne sont pas fondamentalement différents de ceux auxquels l’informatique tente d’apporter des réponses depuis plusieurs décennies.

La correction des algorithmes, la modélisation des problèmes, la complexité des logiciels, leur compréhension, leur sécurité, leur maintenabilité et leur évolution restent des préoccupations centrales, indépendamment de la manière dont le code est produit.

**L’intelligence artificielle ne fait pas disparaître les problèmes historiques de l’informatique. Elle transforme notre manière de les aborder et introduit de nouvelles dimensions, notamment celle de l’économie des tokens.**

## 1. De la calculatrice à l’intelligence artificielle : pourquoi continuer à apprendre ?

L’arrivée de l’intelligence artificielle générative dans l’enseignement de la programmation rappelle, dans une certaine mesure, celle de la calculatrice dans l’enseignement des mathématiques.

La calculatrice a permis d’automatiser de nombreuses opérations autrefois réalisées manuellement. Pourtant, nous n’avons pas cessé d’enseigner l’arithmétique, l’algèbre ou le raisonnement mathématique.

Faire des mathématiques ne consiste pas uniquement à effectuer des calculs. Il s’agit également de comprendre un problème, de choisir une méthode de résolution, de formuler des hypothèses, de construire un raisonnement et d’interpréter les résultats obtenus.

Cependant, l’intelligence artificielle générative va beaucoup plus loin que la calculatrice.

Les grands modèles de langage (LLM, _Large Language Models_) sont désormais capables de proposer des raisonnements mathématiques, de résoudre des équations, de construire des démonstrations, de concevoir des algorithmes, de décomposer des problèmes et de suggérer des architectures logicielles.

Il serait donc réducteur de considérer que l’intelligence artificielle automatise uniquement la production de code, tandis que les activités de raisonnement et de conception resteraient exclusivement humaines.

La distinction traditionnelle entre les tâches d’exécution déléguées à la machine et les tâches intellectuelles réservées à l’humain devient moins nette.

Dès lors, pourquoi continuer à enseigner les mathématiques, l’algorithmique ou la programmation si les machines sont également capables de réaliser une partie des activités intellectuelles associées à ces disciplines ?

La question n’est peut-être plus uniquement de déterminer quelles tâches la machine est capable d’accomplir, mais quelles connaissances sont nécessaires à l’être humain pour comprendre, orienter, évaluer et maîtriser les solutions qu’elle propose.

Un modèle de langage peut produire une démonstration mathématique comportant une erreur difficile à identifier. Il peut concevoir un algorithme fonctionnel mais inefficace, ou proposer une architecture logicielle inadaptée aux contraintes du problème.

Comment apprécier la pertinence de ces propositions sans disposer soi-même des connaissances nécessaires ?

L’apprentissage de la programmation ne se limite pas à la maîtrise de la syntaxe d’un langage. Il mobilise des compétences fondamentales : l’abstraction, la pensée algorithmique, la modélisation, la décomposition des problèmes et le raisonnement logique.

Comprendre les structures de contrôle, les structures de données, la récursivité, la gestion de la mémoire ou la complexité algorithmique permet notamment d’expliquer pourquoi deux programmes produisant le même résultat peuvent présenter des performances et des propriétés très différentes.

L’enjeu pédagogique dépasse donc la simple capacité à vérifier les productions de l’intelligence artificielle. Il concerne également l’acquisition de l’autonomie intellectuelle, du jugement critique et de la capacité à appréhender des problèmes nouveaux.

**Ce n’est pas parce qu’une machine est capable de mobiliser une connaissance que l’acquisition de cette connaissance par l’être humain perd sa pertinence.**

Nous n’enseignons pas les mathématiques pour concurrencer les calculatrices. De la même manière, nous ne devons pas enseigner la programmation pour concurrencer les intelligences artificielles, mais pour permettre aux apprenants de comprendre, de concevoir et de maîtriser les solutions informatiques, quel que soit leur mode de production.

## 2. Les problèmes de correction algorithmique n’ont pas disparu

Cette réflexion me rappelle une discussion avec un ami qui avait créé une application de gestion de stock par des agents IA. Je lui ai posé une question relativement simple :

> Quelle méthode as-tu utilisée pour garantir l’exactitude des calculs lorsque les approvisionnements successifs d’un même produit sont effectués à des prix différents ?

Derrière cette question se cache un problème classique de modélisation, d’algorithmique et de validation fonctionnelle.

Supposons qu’une entreprise réalise les opérations suivantes :

- Achat de 100 unités d’un produit à 10 euros l’unité.
- Achat de 100 unités du même produit à 15 euros l’unité.
- Vente de 120 unités à 20 euros l’unité.

Comment calculer la valeur du stock restant et la marge réalisée ?

Deux méthodes de valorisation peuvent notamment être envisagées : le FIFO (_First In, First Out_), également appelé PEPS (premier entré, premier sorti), et le coût unitaire moyen pondéré (CUMP).

| Indicateur                    |      FIFO |      CUMP |
| ----------------------------- | --------: | --------: |
| Coût total des achats         |   2 500 € |   2 500 € |
| Chiffre d’affaires            |   2 400 € |   2 400 € |
| Coût des marchandises vendues |   1 300 € |   1 500 € |
| Marge brute                   |   1 100 € |     900 € |
| Quantité restante             | 80 unités | 80 unités |
| Valeur du stock restant       |   1 200 € |   1 000 € |

Les deux méthodes sont mathématiquement correctes, mais elles ne produisent pas les mêmes résultats intermédiaires.

Si les 80 unités restantes sont ensuite vendues au même prix, sans nouvel approvisionnement, la marge totale sera identique dans les deux cas, soit 1 500 euros. En revanche, la répartition de cette marge dans le temps sera différente, avec des conséquences potentielles sur les résultats comptables intermédiaires.

Cet exemple permet de distinguer trois dimensions fondamentales :

- **La justesse mathématique** : les opérations arithmétiques sont exactes.
- **La correction algorithmique** : l’algorithme implémente correctement la méthode retenue.
- **La conformité métier** : la méthode choisie correspond aux besoins de l’entreprise et aux règles applicables.

Une intelligence artificielle peut générer une application apparemment fonctionnelle, dotée d’une interface ergonomique et de tableaux de bord, tout en implémentant une méthode de calcul inadaptée.

Elle peut également proposer elle-même les différentes méthodes de valorisation, expliquer leurs avantages et leurs inconvénients, voire recommander une solution. Cela ne garantit toutefois pas que cette recommandation soit adaptée à l’ensemble des contraintes de l’entreprise.

Les travaux de [Perry et al. (2023), publiés à ACM CCS](https://doi.org/10.1145/3576915.3623157), illustrent une difficulté comparable dans le domaine de la sécurité. Dans les conditions expérimentales étudiées, les participants utilisant un assistant de programmation fondé sur l’IA ont produit du code moins sécurisé tout en ayant davantage confiance dans la sécurité de leurs productions.

La capacité à produire une solution convaincante ne constitue donc pas une garantie de sa correction.

**Le véritable enjeu n’est pas seulement de vérifier que le programme calcule correctement, mais aussi de vérifier qu’il effectue le bon calcul.**

Ce problème existait bien avant l’intelligence artificielle générative. Il demeure aujourd’hui, ce qui justifie pleinement la place de l’algorithmique, de la modélisation, de la spécification et des tests dans l’enseignement de la programmation.

## 3. Peut-on également déléguer l’évaluation à l’intelligence artificielle ?

L’un des arguments en faveur de l’apprentissage de la programmation consiste à considérer que les connaissances acquises permettent de vérifier la qualité et la correction du code généré par l’intelligence artificielle.

Cependant, les grands modèles de langage sont également capables d’évaluer du code, d’identifier des erreurs, de proposer des corrections, de générer des tests et d’apprécier la qualité d’une solution.

Cette approche, connue sous le nom de _LLM-as-a-Judge_, consiste à utiliser un modèle de langage comme évaluateur d’une production humaine ou générée par une intelligence artificielle.

Dès lors, si une intelligence artificielle peut produire une solution et qu’une autre peut en évaluer la qualité, pourquoi serait-il encore nécessaire de maîtriser les connaissances mobilisées ?

### Les limites du LLM-as-a-Judge

L’utilisation d’un LLM comme évaluateur ne constitue pas une garantie de correction. Un modèle chargé d’évaluer une solution peut lui-même commettre des erreurs, présenter des biais ou partager certaines limitations avec le modèle ayant produit cette solution.

Les travaux de [Zheng et al. (2023), publiés à NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html), montrent que les LLM peuvent constituer des évaluateurs pertinents pour certaines tâches. Ils mettent néanmoins en évidence plusieurs limites, notamment des biais de position, de verbosité, d’auto-préférence et des capacités de raisonnement limitées.

Dans le cas de notre application de gestion de stock, un premier modèle pourrait générer un algorithme de valorisation des stocks et un second considérer cet algorithme comme correct, sans que la méthode retenue corresponde effectivement aux exigences métier de l’entreprise.

L’accord entre deux modèles ne constitue pas une preuve de correction algorithmique.

Cette situation rappelle un problème historique du génie logiciel : celui de l’oracle de test. Comment déterminer si le résultat produit par un programme est effectivement celui qui était attendu ?

Le recours à l’intelligence artificielle pour générer des tests ne supprime pas davantage cette difficulté. Si le code et les tests reposent sur une même interprétation erronée des spécifications, leur cohérence mutuelle ne garantit pas la conformité du logiciel.

Il ne s’agit donc pas de rejeter l’évaluation automatisée, mais de comprendre ses conditions de validité et de la compléter par des mécanismes de vérification indépendants : spécifications, tests, invariants, analyse statique ou vérification formelle.

Ces mécanismes constituent précisément des sujets historiques de l’enseignement de l’informatique.

### La contamination des données et la généralisation des modèles

Un autre problème mérite également notre attention : celui de la contamination des données (_data contamination_).

Les grands modèles de langage sont entraînés sur des quantités considérables de données pouvant inclure des cours, des exercices corrigés, des articles scientifiques, des dépôts de code et des problèmes de programmation accompagnés de leurs solutions.

Lorsque des problèmes utilisés pour évaluer un modèle figurent également dans ses données d’entraînement, il devient difficile de déterminer si ses performances résultent d’une capacité de généralisation ou, au moins en partie, de la mémorisation de solutions déjà rencontrées.

Un modèle capable de résoudre un exercice classique d’algorithmique est-il nécessairement capable de résoudre une variante inédite de ce même problème ?

Les travaux de [Jain et al. (2025), publiés à ICLR, sur LiveCodeBench](https://proceedings.iclr.cc/paper_files/paper/2025/hash/94074dd5a072d28ff75a76dabed43767-Abstract-Conference.html), proposent un dispositif d’évaluation régulièrement alimenté par de nouveaux problèmes de programmation afin de limiter les risques de contamination des données.

Plus récemment, les travaux de [Zheng et al. (2025), publiés à NeurIPS, sur LiveCodeBench Pro](https://proceedings.neurips.cc/paper_files/paper/2025/hash/9712b78386cebdc3db7f1a48c2d20edb-Abstract-Datasets_and_Benchmarks_Track.html), mettent en évidence des difficultés persistantes dans certaines tâches de programmation compétitive nécessitant un raisonnement algorithmique complexe.

Ce problème n’est pas entièrement nouveau. La séparation entre les données d’apprentissage et les données de test constitue depuis longtemps un principe fondamental de l’apprentissage automatique.

Il existe également un parallèle intéressant avec l’enseignement. Un étudiant capable de reproduire la solution d’un exercice déjà rencontré ne maîtrise pas nécessairement les concepts permettant de résoudre un problème inédit.

Dans les deux cas, la réussite d’une tâche ne suffit pas à démontrer une capacité de généralisation.

| Capacité observée                     | Ce qu’elle ne garantit pas nécessairement   |
| ------------------------------------- | ------------------------------------------- |
| Générer du code                       | La correction du programme.                 |
| Résoudre un exercice                  | La capacité de généralisation.              |
| Produire une démonstration            | La validité du raisonnement.                |
| Générer des tests                     | La pertinence des résultats attendus.       |
| Évaluer une solution                  | La fiabilité de l’évaluation.               |
| Proposer une architecture             | Son adéquation aux contraintes du problème. |
| Obtenir un bon score sur un benchmark | L’absence de contamination des données.     |

La question de l’évaluation des connaissances, de la correction des programmes et de la généralisation des solutions reste donc centrale, qu’il s’agisse d’évaluer des apprenants ou des intelligences artificielles.

## 4. De la qualité logicielle à l’économie des tokens

Au-delà de la correction des programmes, le génie logiciel s’intéresse depuis plusieurs décennies à leur lisibilité, leur complexité, leur maintenabilité et leur capacité à évoluer.

C’est dans cette perspective que nous enseignons la modularité, le faible couplage, la forte cohésion, la séparation des responsabilités, le nommage explicite ou encore les principes SOLID, DRY (_Don't Repeat Yourself_) et KISS (_Keep It Simple_).

Historiquement, ces bonnes pratiques visent notamment à réduire les efforts nécessaires à la compréhension et à la maintenance des logiciels par les développeurs humains.

L’émergence des agents de développement fondés sur les grands modèles de langage introduit une nouvelle dimension : l’économie des tokens.

Les modèles de langage traitent les informations sous forme de tokens, correspondant à des unités de texte pouvant représenter des mots, des fragments de mots, des symboles ou des éléments de code.

Pour comprendre un logiciel, corriger une erreur ou ajouter une fonctionnalité, un agent IA doit généralement explorer le code, identifier les composants concernés, analyser leurs dépendances, produire des modifications et vérifier les résultats.

Ces opérations mobilisent des ressources et peuvent nécessiter plusieurs interactions avec le modèle. Elles ont également un coût économique lorsque l’utilisation du modèle est facturée en fonction du nombre de tokens traités.

Dès lors, une question mérite d’être posée :

**Les propriétés qui rendent un logiciel plus facilement maintenable par un développeur humain permettent-elles également de réduire la consommation de tokens nécessaire à sa maintenance par une intelligence artificielle ?**

Les problèmes historiques du génie logiciel pourraient ainsi trouver de nouvelles manifestations.

| Problème historique                     | Conséquence potentielle dans un développement assisté par IA        |
| --------------------------------------- | ------------------------------------------------------------------- |
| Complexité excessive                    | Multiplication des analyses nécessaires à la compréhension du code. |
| Couplage élevé                          | Augmentation du nombre de dépendances à explorer.                   |
| Faible cohésion                         | Difficulté à localiser les fonctionnalités pertinentes.             |
| Duplication du code                     | Redondance des informations transmises au modèle.                   |
| Nommage ambigu                          | Besoin d’explications ou d’analyses supplémentaires.                |
| Documentation insuffisante              | Difficulté à comprendre les règles métier.                          |
| Absence de tests                        | Multiplication des cycles de validation et de correction.           |
| Mauvaise séparation des responsabilités | Élargissement du périmètre des interventions.                       |

Les travaux de [Zhang et al. (2023), publiés à EMNLP, sur RepoCoder](https://aclanthology.org/2023.emnlp-main.151/), montrent notamment l’intérêt de sélectionner les informations pertinentes à l’échelle d’un dépôt logiciel pour améliorer les performances de complétion du code.

Toutefois, les travaux de [Kang et al. (2024), publiés dans Findings of EMNLP](https://aclanthology.org/2024.findings-emnlp.676/), invitent à nuancer l’idée selon laquelle la modularité améliorerait systématiquement les performances des modèles de génération de code.

Une architecture modulaire peut également introduire davantage de fichiers, d’interfaces et de niveaux d’abstraction. De même, une documentation détaillée peut augmenter le volume de tokens transmis tout en facilitant la compréhension du problème et en limitant les erreurs ultérieures.

Un nom de variable explicite peut nécessiter davantage de tokens qu’un nom abrégé, mais éviter plusieurs interactions supplémentaires destinées à comprendre son rôle.

La relation entre qualité logicielle et consommation de tokens n’est donc ni nécessairement directe ni systématique. Elle mérite d’être étudiée expérimentalement.

L’enjeu n’est pas de produire le code le plus court possible, mais de concevoir des logiciels dont la compréhension et l’évolution mobilisent efficacement les ressources disponibles, qu’elles soient humaines ou computationnelles.

## 5. La qualité logicielle comme facteur d’efficacité économique

Reprenons notre exemple de gestion de stock.

Imaginons deux versions fonctionnellement équivalentes de cette application, mais présentant des propriétés architecturales différentes.

| Application fortement couplée                 | Application modulaire                               |
| --------------------------------------------- | --------------------------------------------------- |
| Règles métier dispersées                      | Règles métier regroupées dans des composants dédiés |
| Calculs intégrés aux autres traitements       | Composants de calcul indépendants                   |
| Dépendances nombreuses                        | Dépendances maîtrisées                              |
| Duplication des traitements                   | Réutilisation des traitements                       |
| Tests difficiles à isoler                     | Tests unitaires ciblés                              |
| Périmètre d’analyse potentiellement important | Périmètre d’analyse potentiellement réduit          |

Soumettons maintenant à un agent IA une même demande d’évolution : ajouter une nouvelle méthode de valorisation des stocks.

Dans le premier cas, l’agent pourrait être amené à explorer de nombreux fichiers, à analyser plusieurs dépendances et à effectuer différentes modifications pour préserver la cohérence de l’application.

Dans le second cas, il pourrait concentrer son intervention sur les composants directement concernés et leurs tests associés.

Cette différence pourrait se traduire par une variation du nombre de tokens consommés, du temps nécessaire à l’intervention et du coût global de la modification.

La question devient encore plus intéressante lorsque plusieurs agents interviennent successivement sur un même logiciel.

Un premier agent peut générer du code, un deuxième l’évaluer selon une approche _LLM-as-a-Judge_, tandis qu’un troisième propose des corrections. Chaque intervention peut entraîner une consommation supplémentaire de tokens.

Une spécification ambiguë, une architecture difficile à comprendre ou des mécanismes de validation insuffisants pourraient ainsi conduire à multiplier les cycles de génération, d’évaluation et de correction.

À l’inverse, des spécifications explicites, des tests exécutables, des invariants et une architecture adaptée pourraient permettre de limiter certaines de ces interactions.

Pendant plusieurs décennies, les conséquences d’une mauvaise qualité logicielle ont principalement été appréhendées à travers le temps de développement, les coûts de maintenance, les difficultés d’évolution et les risques d’erreurs.

Avec l’intelligence artificielle générative, de nouveaux indicateurs peuvent compléter cette évaluation : le nombre de tokens consommés, le nombre d’interactions avec le modèle, le volume de contexte nécessaire et le coût des interventions automatisées.

Cette perspective ouvre plusieurs questions de recherche :

- Dans quelle mesure la qualité logicielle influence-t-elle la consommation de tokens ?
- Quelles métriques de qualité logicielle permettent de prédire cette consommation ?
- Quelles bonnes pratiques de programmation contribuent le plus à l’efficacité des agents IA ?
- Le refactoring d’un logiciel permet-il de réduire le coût des interventions ultérieures ?
- Une meilleure qualité logicielle permet-elle de réduire simultanément les coûts, les erreurs et les régressions ?

Il ne s’agit plus uniquement d’étudier la capacité de l’intelligence artificielle à produire du code de qualité, mais également d’étudier **l’influence de la qualité initiale du code sur l’efficacité de l’intelligence artificielle**.

Cette perspective inverse en quelque sorte la problématique habituellement abordée.

L’objectif ne serait donc pas simplement de mesurer combien de tokens sont nécessaires pour produire une solution, mais combien de tokens sont nécessaires pour produire une solution dont la correction et la qualité ont été établies selon des critères explicites.

Si cette relation était confirmée expérimentalement, elle apporterait une justification économique supplémentaire à l’enseignement des bonnes pratiques de programmation.

Elle pourrait également ouvrir des perspectives en matière de sobriété numérique, même si la consommation de tokens ne constitue pas, à elle seule, une mesure directe de la consommation énergétique.

## 6. Quelles conséquences pour l’enseignement de la programmation ?

L’intelligence artificielle nous invite à repenser nos pratiques pédagogiques, mais pas nécessairement à remettre en question les fondamentaux que nous enseignons.

Il convient notamment de distinguer la capacité à réaliser une tâche avec une intelligence artificielle de l’acquisition des compétences nécessaires à sa réalisation.

Un étudiant capable de produire une application avec une intelligence artificielle ne maîtrise pas nécessairement les concepts informatiques mobilisés dans cette application.

Cette distinction fait notamment l’objet des travaux de [Kazemitabaar et al. (2023), publiés à ACM CHI](https://doi.org/10.1145/3544548.3580919), consacrés à l’utilisation des générateurs de code dans l’apprentissage de la programmation. Ces recherches invitent à examiner les effets de l’assistance générative sur les apprentissages, au-delà de la réussite immédiate des exercices.

L’enseignement doit donc continuer à développer les compétences fondamentales de la programmation, tout en intégrant les nouvelles possibilités offertes par l’intelligence artificielle.

| Compétence enseignée       | Finalité traditionnelle                  | Finalité supplémentaire à l’ère de l’IA                    |
| -------------------------- | ---------------------------------------- | ---------------------------------------------------------- |
| Algorithmique              | Concevoir des solutions correctes.       | Spécifier et évaluer les algorithmes générés.              |
| Structures de données      | Organiser efficacement les informations. | Apprécier la pertinence des solutions proposées.           |
| Complexité algorithmique   | Analyser les performances.               | Détecter les implémentations inefficaces.                  |
| Lecture du code            | Comprendre un programme existant.        | Évaluer et contrôler le code généré.                       |
| Modélisation               | Formaliser les besoins.                  | Orienter et évaluer les propositions des LLM.              |
| Modularité                 | Faciliter la maintenance.                | Permettre des interventions ciblées.                       |
| Faible couplage            | Limiter les impacts des modifications.   | Limiter potentiellement les dépendances à analyser.        |
| Documentation              | Transmettre les connaissances.           | Fournir un contexte pertinent aux agents IA.               |
| Tests                      | Vérifier le comportement du programme.   | Valider indépendamment les modifications générées.         |
| Refactoring                | Améliorer la qualité du code.            | Réduire potentiellement le coût des interventions futures. |
| Méthodologie expérimentale | Évaluer scientifiquement une solution.   | Évaluer les LLM et maîtriser les biais expérimentaux.      |

### L’économie des tokens comme support pédagogique

L’économie des tokens pourrait également devenir un support pédagogique permettant d’illustrer concrètement les conséquences des choix de conception logicielle.

On pourrait, par exemple, demander aux étudiants de développer deux versions fonctionnellement équivalentes d’une application de gestion de stock, présentant des niveaux différents de modularité, de couplage et de duplication du code.

Les étudiants seraient ensuite invités à soumettre les mêmes demandes d’évolution à un agent IA, dans des conditions expérimentales comparables, et à mesurer :

- La consommation totale de tokens en entrée et en sortie.
- Le coût des interactions.
- Le nombre d’itérations nécessaires.
- Le temps de réalisation.
- La correction fonctionnelle des solutions.
- Les éventuelles régressions introduites.

Pour rendre cette expérimentation pertinente, il serait nécessaire de contrôler les modèles utilisés, les instructions fournies, les mécanismes de sélection du contexte et les critères de validation.

Il serait également intéressant de proposer des tâches inédites afin de limiter les risques de contamination des données et de ne pas faire reposer l’évaluation exclusivement sur un LLM-as-a-Judge.

Les résultats pourraient ensuite être mis en relation avec différentes métriques classiques du génie logiciel, telles que la complexité cyclomatique, le couplage, la cohésion ou le taux de duplication du code.

Une telle activité permettrait de relier l’apprentissage de la programmation, les principes du génie logiciel, l’expérimentation scientifique et l’utilisation raisonnée de l’intelligence artificielle.

Elle permettrait également de rendre plus tangibles certaines notions dont les bénéfices sont parfois difficiles à percevoir par les étudiants lors de leurs premiers projets informatiques.

Pourquoi respecter le principe de séparation des responsabilités ? Pourquoi limiter le couplage entre les composants ? Pourquoi écrire des tests lorsque le programme semble fonctionner ? Pourquoi consacrer du temps à améliorer la qualité d’un code qui répond déjà aux besoins immédiats ?

Ces questions, qui se posaient déjà avant l’intelligence artificielle, pourraient désormais être abordées à travers de nouveaux indicateurs et de nouvelles situations pédagogiques.

### Repenser les modalités d’apprentissage sans abandonner les fondamentaux

Comme pour la calculatrice dans l’enseignement des mathématiques, il devient nécessaire de déterminer ce qui doit être maîtrisé par l’apprenant et ce qui peut être délégué à la machine.

Il reste pertinent de préserver des situations d’apprentissage sans assistance générative, mais également de proposer des activités dans lesquelles l’intelligence artificielle est pleinement intégrée au processus de résolution des problèmes.

L’objectif n’est pas uniquement de former des étudiants capables de détecter les erreurs des LLM. Il s’agit également de leur permettre d’acquérir les compétences intellectuelles nécessaires pour comprendre des problèmes nouveaux, élaborer leurs propres solutions, comparer différentes approches et apprécier les conséquences de leurs décisions.

L’enseignement de la programmation ne doit donc pas être remplacé par celui de l’utilisation des outils génératifs. Ces deux dimensions doivent être articulées.

**Il existe une différence fondamentale entre réussir à faire fonctionner un programme, comprendre pourquoi il fonctionne et être capable de déterminer s’il répond effectivement au problème posé.**

## Conclusion : les problèmes d’hier sont aussi ceux d’aujourd’hui

L’intelligence artificielle ne fait pas disparaître les problèmes fondamentaux de la programmation et du génie logiciel.

La nécessité de formaliser les besoins, de concevoir des algorithmes corrects, de maîtriser la complexité, de structurer les logiciels, de vérifier leur comportement et de garantir leur maintenabilité demeure.

Les questions relatives à la fiabilité des évaluations, à la généralisation des solutions et à la maîtrise des coûts ne sont pas davantage nouvelles.

Ce sont les outils, les acteurs et les modalités d’évaluation des conséquences de ces problèmes qui évoluent.

La calculatrice n’a pas rendu les mathématiques obsolètes. Les compilateurs n’ont pas supprimé la nécessité de comprendre la programmation. Les environnements de développement n’ont pas fait disparaître les problèmes de qualité logicielle.

L’intelligence artificielle générative s’inscrit dans cette continuité, avec une différence importante : elle intervient désormais non seulement dans l’exécution des tâches, mais également dans les activités de raisonnement, de conception et d’évaluation.

Pendant plusieurs décennies, nous avons enseigné les bonnes pratiques de programmation pour faciliter la compréhension et la maintenance des logiciels par les humains. Il devient désormais pertinent de nous interroger sur leur contribution à l’efficacité des intelligences artificielles qui interviennent sur ces mêmes logiciels.

L’économie des tokens pourrait ainsi constituer une nouvelle dimension de l’évaluation de la qualité logicielle et un nouvel argument en faveur de l’enseignement des fondamentaux de l’informatique.

Cette perspective ne doit cependant pas nous conduire à réduire la qualité d’un logiciel à sa consommation de tokens. La correction, la sécurité, la fiabilité et l’adéquation aux besoins restent des exigences prioritaires.

Le véritable défi pédagogique consiste à former des individus capables non seulement de produire du code, mais également de comprendre, de concevoir, de vérifier et de faire évoluer des solutions informatiques, indépendamment de leur mode de production.

Il ne s’agit donc pas de continuer à enseigner la programmation exactement comme hier, mais de comprendre pourquoi les connaissances que nous enseignions hier restent pertinentes aujourd’hui et comment elles peuvent être mobilisées dans de nouveaux contextes.

**Les problèmes d’hier sont aussi ceux d’aujourd’hui. L’intelligence artificielle ne rend pas les fondamentaux de la programmation et du génie logiciel obsolètes. Elle nous invite à les réexaminer à travers de nouveaux usages, de nouveaux indicateurs, de nouvelles pratiques pédagogiques et de nouvelles contraintes économiques.**

## Références bibliographiques

- Jain, N., Han, K., Gu, A., Li, W.-D., Yan, F., Zhang, T., Wang, S. I., Solar-Lezama, A., Sen, K., & Stoica, I. (2025). LiveCodeBench: Holistic and Contamination Free Evaluation of Large Language Models for Code. _International Conference on Learning Representations (ICLR 2025)_. [Article](https://proceedings.iclr.cc/paper_files/paper/2025/hash/94074dd5a072d28ff75a76dabed43767-Abstract-Conference.html).

- Kang, D., Seo, K., & Kim, T. (2024). Revisiting the Impact of Pursuing Modularity for Code Generation. _Findings of the Association for Computational Linguistics: EMNLP 2024_, pp. 11561–11571. [https://doi.org/10.18653/v1/2024.findings-emnlp.676](https://doi.org/10.18653/v1/2024.findings-emnlp.676).

- Kazemitabaar, M., Chow, J., Ma, C. K. T., Ericson, B. J., Weintrop, D., & Grossman, T. (2023). Studying the Effect of AI Code Generators on Supporting Novice Learners in Introductory Programming. _Proceedings of the 2023 CHI Conference on Human Factors in Computing Systems (CHI 2023)_. [https://doi.org/10.1145/3544548.3580919](https://doi.org/10.1145/3544548.3580919).

- Perry, N., Srivastava, M., Kumar, D., & Boneh, D. (2023). Do Users Write More Insecure Code with AI Assistants? _Proceedings of the 2023 ACM SIGSAC Conference on Computer and Communications Security (CCS 2023)_. [https://doi.org/10.1145/3576915.3623157](https://doi.org/10.1145/3576915.3623157).

- Zhang, F., Chen, B., Zhang, Y., Keung, J., Liu, J., Zan, D., Mao, Y., Lou, J.-G., & Chen, W. (2023). RepoCoder: Repository-Level Code Completion Through Iterative Retrieval and Generation. _Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP 2023)_. [https://doi.org/10.18653/v1/2023.emnlp-main.151](https://doi.org/10.18653/v1/2023.emnlp-main.151).

- Zheng, L., et al. (2023). Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena. _Advances in Neural Information Processing Systems_, vol. 36 (NeurIPS 2023), Datasets and Benchmarks Track. [Article](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html).

- Zheng, Z., Cheng, Z., Shen, Z., Zhou, S., Liu, K., He, H., Li, D., Wei, S., Hao, H., Yao, J., Sheng, P., Wang, Z., Chai, W., Korolova, A., Henderson, P., Arora, S., Viswanath, P., Shang, J., & Xie, S. (2025). LiveCodeBench Pro: How Do Olympiad Medalists Judge LLMs in Competitive Programming? _Advances in Neural Information Processing Systems_, vol. 38 (NeurIPS 2025), Datasets and Benchmarks Track. [Article](https://proceedings.neurips.cc/paper_files/paper/2025/hash/9712b78386cebdc3db7f1a48c2d20edb-Abstract-Datasets_and_Benchmarks_Track.html).
