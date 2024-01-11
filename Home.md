# Classroom Scheduling CLI


## Vue d'ensemble


L'interface de programmation des salles de classe est un programme en ligne de commande conçu pour planifier et consulter l'utilisation des salles de classe dans un cadre universitaire. Il utilise un analyseur pour extraire les données fournies et offre diverses fonctionnalités liées à la planification et à la disponibilité des salles.


## Installation


Comme nous l'avons mentionné, l'interface de programmation des salles de classe ne nécessite pas d'étapes d'installation supplémentaires. Les utilisateurs peuvent cloner le dépôt et commencer à l'utiliser directement.


```bash
$ git clone https://github.com/your-username/classroom-scheduler.git
$ cd classroom-scheduler
$ ./scheduler-cli
```


## Usage


### Afficher les informations sur les salles (afficheSalle)


```bash
$ ./scheduler-cli afficheSalle
```


Cette commande fournit des informations sur les salles disponibles.


### Afficher les informations de capacité (afficheCapacite)


``bash
$ ./scheduler-cli afficheCapacite
```


Obtenir des détails sur la capacité des différentes salles.


### Vérifier la disponibilité des salles (dispoSalle)


``bash
$ ./scheduler-cli dispoSalle
```


Vérifier la disponibilité d'une salle spécifique.


### Vérifier la disponibilité d'un créneau horaire (disoCreneaux)


``bash
$ ./scheduler-cli disoCreneaux
```


Vérifier si un créneau horaire spécifique est disponible.


### Voir le calendrier (calendrier)


``bash
$ ./scheduler-cli calendrier
```


Affiche le calendrier de planification.


### Informations sur les salles de fichiers (classementSalle)


``bash
$ ./scheduler-cli classementSalle
```


Enregistrer de nouvelles informations sur les salles dans le système.


### Afficher le planning conforme (edtConforme)


``bash
$ ./scheduler-cli edtConforme
```


Affiche les horaires conformes à des critères spécifiques.


### Vérifier le taux d'occupation (tauxOccupation)


``bash
$ ./scheduler-cli tauxOccupation
```


Vérifie le taux d'occupation des salles de classe.


## Contribuer


Si vous souhaitez contribuer à l'interface de programmation des salles de classe, suivez les étapes suivantes :


1. Ouvrez le dépôt.
2. Créez une nouvelle branche (`git checkout -b feature/new-feature`).
3. Faire des changements et les livrer (`git commit -am 'Add new feature'`).
4. Pousser vers la branche (`git push origin feature/nouvelle-fonctionnalité`).
5. Ouvrez une demande d'extraction.


## Licence


Ce projet est sous licence [Jperrin_Metienne_Mchouai_DMbouch] 




N'hésitez pas à personnaliser davantage le modèle ou à me faire part de toute modification spécifique que vous souhaiteriez apporter !