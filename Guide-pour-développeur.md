
## Structure du programme
L'architecture actuelle du code permet une compréhension rapide en regroupant les fichiers de façon logique :

* `commands` contient le code des commandes du cli
* `parsers` contient les éléments nécessaires au parsing dans le logiciel
* `utils` contient des fonctions utilitaires variées
* `data` contient les fichiers CRU gérés par le logiciel

En outre le fichier index.js à la racine du projet sert de point d'entrée dans le logiciel.

## Pistes d'évolution
Vous pouvez retrouver ci-dessous le rapport de la première phase de test réalisé par notre équipe durant laquelle nous avons pu identifier des axes clés d'amélioration :

[plan de test et resultats](https://docs.google.com/document/d/1fGPeXz61Qn11nilCpOYZWJj3qYKUMc1-wHnKv7xgObk/edit?usp=sharing)

### Axes majeurs d'amélioration
* Mise en place d'une base de **test unitaire**, totalement absent du code source pour le moment.
* Ajout d'un **système de mémoire** pour permettre à la commande loadcal de remplir la fonction voulue et décrite dans le cahier des charges.
* Refactoring pour organiser le code via un modèle d'architecture plus standardisé et faciliter ainsi sa compréhension et sa modification. Etant donné son organisation actuelle une organisation inspirée du [DDD](https://en.wikipedia.org/wiki/Domain-driven_design) pourrait être envisagé comme l'une des options les plus simples, une architecture multi-tiers est également une o

ption raisonnable.
* Complétion des éléments manquants du cahier des charges en s'appuyant sur le [document de référence](https://github.com/user-attachments/files/18379223/Bisou_cc_SujetA.docx.pdf) et sur les issues ouvertes.