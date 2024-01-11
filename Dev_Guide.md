

# Guide du développeur


## Organisation du code source


### 1. Structure du projet


Le projet est organisé en fichiers individuels, chacun dédié à une fonctionnalité spécifique (spec). Ces fichiers contiennent des fonctions d'exécution encapsulées, qui sont actuellement utilisées pour les tests et le débogage par le biais de la fonction principale. La structure de base du projet repose sur la modularité de ces spécifications.


### 2. Modularité


Chaque fonctionnalité (spec) est isolée dans son propre fichier, ce qui favorise la modularité et la séparation des préoccupations. Les limites entre les composants sont clairement définies, ce qui contribue à la maintenabilité et à la facilité de compréhension.


### 3. Dépendances


Les dépendances externes sont gérées efficacement et les lignes directrices pour les ajouter ou les mettre à jour doivent être respectées. Cela garantit une base de code stable et bien entretenue.


### 4. Configuration


Les fichiers de configuration sont bien placés dans la structure du projet, et les directives pour la gestion des configurations dans différents environnements sont documentées.


### 5. Documentation


Bien qu'il y ait de la documentation dans le README et des commentaires dans le code, il faut envisager d'étendre la documentation pour fournir une ressource plus complète aux développeurs. Cela peut inclure une documentation en ligne dans les fichiers de code et un dossier de documentation externe.


## Direction de l'évolution future


### 1. Fonctionnalités prévues


L'évolution prochaine du projet vise à introduire une interface visuelle à travers un environnement web. Envisagez de détailler les caractéristiques spécifiques prévues pour cette interface et la manière dont elles amélioreront l'expérience de l'utilisateur.

