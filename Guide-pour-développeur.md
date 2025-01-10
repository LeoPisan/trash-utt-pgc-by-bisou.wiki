# Bienvenu sur le guide développeur !

## Structure du programme
L'architecture actuelle du code permet une compréhension rapide en regroupant les fichiers de façon logique (dossier commandes, data, parser...)



## Pistes d'évolution
Vous pouvez retrouver ci-dessous le rapport de la première phase de test réalisé par notre équipe durant laquelle nous avons pu identifier des axes clés d'amélioration :

[plan de test et resultats](https://docs.google.com/document/d/1fGPeXz61Qn11nilCpOYZWJj3qYKUMc1-wHnKv7xgObk/edit?usp=sharing)

### Axes majeurs d'amélioration
* mise en place d'une base de **test unitaire**, totalement absent du code source pour le moment
* ajout d'un **système de mémoire** pour permettre à la commande loadcal de remplir la fonction voulu
* refactoring pour séparer le code en couches afin d'améliorer les tests et permettre l'implémentation de TU 