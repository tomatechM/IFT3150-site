---
title: Suivi du projet
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Suivi de projet

---
## Lien des mises en commun : 

### [Mise en commun 1](https://udemontreal-my.sharepoint.com/:p:/g/personal/mohamed_mehdi_atmani_umontreal_ca/IQAEOBc2Z_5NSrTx8ha7Oi7BAY53TATuqxRmIAv88crx_ps?e=V0P4dc)

### [Mise en commun 2](https://udemontreal-my.sharepoint.com/:p:/g/personal/mohamed_mehdi_atmani_umontreal_ca/IQC_bgouBvH7S4iYetyZEY4tAW-655CvScMZRBnLeAcwM0Q?e=fygRPZ)

### [Mise en commun 3](https://udemontreal-my.sharepoint.com/:p:/g/personal/mohamed_mehdi_atmani_umontreal_ca/IQArtB1h9lHVRoomdeZpRFHMAfTww5N10RtOQmy0RJ5fEMM?e=1muhLv)

### [Présentation finale](https://udemontreal-my.sharepoint.com/:p:/g/personal/mohamed_mehdi_atmani_umontreal_ca/cQqwBu8VI-j0QZgEB_0SB5_WEgUD8hxiMM42_ke1qNq8rXAKkg)



## Semaine 1-2 (7-19 septembre)

### Objectifs de la période
- Clarifier la problématique.
- Étudier les articles scientifiques sur le code review.
- Lire la documentation du projet.
- Compléter une vue d'ensemble du projet ainsi qu'une méthodologie initiale.
- Tester l'application en tant qu'utilisateur.

### Travail réalisé

!!! abstract "Avancement"
    - [x] Clarifier la problématique
    - [x] Étudier plus au sujet du code review
    - [x] Compléter une vue d'ensemble initiale du projet
    - [x] Tester l'application en tant qu'utilisateur
    - [ ] Lire la documentation du projet



### Décisions et ajustements

- Les résultats des outils automatisés seront vérifiés manuellement avant d'être considérés comme des problèmes confirmés.
- Après la lecture de la documentation, je me suis aperçu qu'il y a déjà des analyses statiques effectuées avec des outils tels que Ruff et Mypy. Donc la section de l'analyse statique énoncé dans la vue d'ensemble sera mise de côté pour d'autres sections plus importantes.


### Difficultés rencontrées

!!! warning "Difficultés"
    - Problème de l'éxecution de l'application
        - Dans le README, il est indiqué que, pour lancer l'application FinScope, il suffit d'installer les dépendances dans `requirements.txt` mais ce n'est pas le cas.
        - Résolu après installé les dépendances dans `requirements-dev.txt` du côté développeur.

## Semaine 3-4 (20 septembre - 3 octobre)

### [Mise en commun 1](https://udemontreal-my.sharepoint.com/:p:/g/personal/mohamed_mehdi_atmani_umontreal_ca/IQAEOBc2Z_5NSrTx8ha7Oi7BAY53TATuqxRmIAv88crx_ps?e=V0P4dc)

### Objectifs de la période
- Éxécuter les tests implémentés et étudier la couverture des tests
- Finir la lecture de la documentation
- Commencer l'analyse de l'architecture du code

### Travail réalisé

!!! abstract "Avancement"
    - [x] Éxécution des tests implémentés et étude de la couverture des tests
        - 1365 tests passés avec une couverture de tests de 93%
    - [x] Finir la lecture de la documentation
    - [x] Commencer l'analyse de l'architecture du code
        - La première analyse a été réalisé pour le module /transactions, un module important qui comporte 10 fichiers de code.
        - L'analyse s'est basé sur 3 points :
            - La lisibilité du code (la qualité des commentaires)
            - Le code respecte-t-il les règles d'architecture de la documentation AGENTS.md ?
            - Le code respecte-t-il les normes de qualité logiciel (faible couplage et forte cohésion)

### Décisions et ajustements

!!! info "Décisions"
    - Suite à la première analyse, il y aura un changement sur le plan de l'analyse. 
    -  Plus précisemment, au lieu de regrouper les problèmes observés et en recommander des corrections :
        - Développer une généralisation des problèmes qui se répètent à plusieurs reprises partout dans le code. Cela permettra de déterminer les points faibles et les mauvaises pratiques à prendre en compte lors de l'utilisation d'un agent IA
        - Ensuite, de ces généralisations, déterminer des solutions applicables pour chaque cas.


## Semaine 5-6 (4 octobre - 17 octobre)

### Objectifs de la période
- Après l'analyse du module /transactions, continuer l'analyse sur le reste du code src/finance_app/modules.
- Déterminer les points faibles, erreurs, code smells, qui se répètent dans plusieurs modules.

### Travail réalisé

!!! abstract "Avancement"
    - [x] Analyse manuelle de src/finance_app/modules complété
    - [x] Plusieurs problèmes communs on été repéré, tels que le fait que certains fichiers construisent des urls alors qu'il y a déjà un fichier urls.py fait pour ça.


### Décisions et ajustements

!!! info "Décisions"
    - Suite à cette analyse, la première décision prise avec le superviseur est de faire des GitHub Issues sur les différents problèmes trouvés. Les GitHub issues doivent être sous forme de prompt pour l'agent (plusieurs étapes claires pour régler le problème). 
    - Ces GitHub issues vont nous permettre de voir comment l'agent règle les différents problèmes et, si possible, déterminer le type de prompt qui marchent mieux pour ce genre de problèmes.
    - Approfondir l'analyse de l'architecture de /modules en analysant les dépendances, packages, et développer un diagramme de call graph pour analyser les appels de fonctions.



## Semaine 6-7 (18 octobre - 31 octobre)

### Objectifs de la période
- Créer des Github issues sur les différents problèmes trouvés sous forme de prompt.
- Approfondir l'analyse de l'architecture de /modules en utilisant l'outil Pyan3 et GraphViz pour faire une analyse statique des dépendences et des appels de fonctions.

### Travail réalisé

!!! abstract "Avancement"
    - [x] Création de 3 GitHub issues parents avec plusieurs sub-issues sur chacun des 3 Issues.
        - Le premier Github issue est sur le problème de traductibilité des messages (string) du côté utlisateur. Plusieurs fonctions retournent un string à l'utilisateur directement, alors qu'il devrait utiliser une fonction gettext() pour garantir la traductibilité en français ou en anglais.
        - Le deuxième est sur le problème de constructions d'urls. Il y a plusieurs modules qui construisent des urls dans des fichiers comme service.py alors que le module lui-même contient un fichier urls.py qui construit déjà ces urls.
        - Le troisième est sur le problème de certaines fonctions dans repository.py qui ne font qu'une lecture simple de la base de données alors que le module contient déjà queries.py qui, selon la documentation, s'occupe du côté lecture de la base de données.
        - En prenant ces 3 Issues comme parents, les sub-issues correspondent aux cas spécifiques trouvés dans chaque module. 
    - [x] Utilisation de Pyan3 pour construire des call graphs et des graphes de dépendences pour chaque module.
        - Les calls graphs ont permis de trouver des grosses chaînes d'appels de fonctions (jusqu'à 22 appels) et d'autres chaînes ont révélés des appels de fonctions qui ne servent que d'un wrapper inutile.
        - Les graphes de dépendences ont permis de confirmer que les dépendences entre les différents fichiers dans chaque module respectent la documentation (Par exemple, que service.py ne dépend pas de controller.py).

### Décisions et ajustements

!!! info "Décisions"
    - Les graphes de dépendences et d'appels de fonctions construit avec pyan3 ne permettent pas de visualiser les connexions entre les difféents modules. En plus, tenter de construire un graphe sur le dossier /modules au complet pour voir ces connexions entre modules est soit impossible car le fichier .dot est beaucoup trop grand pour pouvoir render un graphe, ou trop complexe pour analyser quoi que ce soit.  
    - Ainsi, la prochaine étape sera de déterminer un moyen de construire un graphe avec seulement 2 ou 3 modules maximum à la fois.

## Semaine 8-9 (1 novembre - 14 novembre)

### [Mise en commun 2](https://udemontreal-my.sharepoint.com/:p:/g/personal/mohamed_mehdi_atmani_umontreal_ca/IQC_bgouBvH7S4iYetyZEY4tAW-655CvScMZRBnLeAcwM0Q?e=fygRPZ)

### Objectifs de la période
- Créer des graphes de dépendences plus appropriés pour étudier les liens inter-modules.
- Utiliser SonarQube pour compléter l'analyse du code.
- Déterminer un plan pour l'étude des tests

### Travail réalisé

!!! abstract "Avancement"
    - [x] Création de graphes de dépendences pour seulement 2 modules à la fois.
        - le graphe de dépendences entre le module /transactions et /categories indique que repository dépend du service de categories, ce qui est un problème.
        - Ce même problème a été repéré dans plusieurs autres modules qui ont un lien avec categories.
        - Plusieurs modules comme /dashboard et /reports ont des fonctions dans queries.py qui appelent des fonctions de repository.py de /merchants.
    - [] Utilisation de SonarQube pour compléter l'analyse du code.
        - Les issues relevés dans sonarqube ne sont pas vraiment intéréssants. En d'autres termes, les rules utilisés par sonarQube par défault dans son analyse ne sont pas adapté pour ce projet.
    - [] Début de l'étude des tests
        - Passer manuellement sur les différents tests et déterminer lesquels sont inutiles.
        - Utiliser les call graphs et l'analyse faite dans les semaines précédentes pour déterminer que la couverture des tests est correct et qu'il y a des tests pour les fonctions plus importantes. Plus précisémment, trouver les fonctions avec le plus de liens dans les call graphs (des fonctions qui appelent beaucoup d'autres fonctions et des fonctions qui sont appelés beaucoup) pour s'assurer qu'ils sont bien testés. 

### Décisions et ajustements

!!! info "Décisions"
    - Activer et désactiver les règles nécéssaires dans SonarQube pour obtenir une analyse plus adéquate pour notre projet.
    - Après discussion avec le superviseur Eugene, tester si l'application fonctionne lorsque la base de données est en remote et non pas en local.


## Semaine 10-11 (15 novembre - 28 novembre)

### [Mise en commun 3](https://udemontreal-my.sharepoint.com/:p:/g/personal/mohamed_mehdi_atmani_umontreal_ca/IQArtB1h9lHVRoomdeZpRFHMAfTww5N10RtOQmy0RJ5fEMM?e=1muhLv)

### Objectifs de la période
- Trouver des règles appropriés pour recevoir une analyse plus intéressante de SonarQube
- Résoudre les GitHub Issues trouvés et transformés sous formes de prompts avec la méthode agentique
- Analyser les tests

### Travail réalisé

!!! abstract "Avancement"
    - [x] SonarQube
        - Même en jouant avec les règles disponibles dans SonarQube, les résultats ne permettent pas de trouver de nouveaux problèmes que l'analyse manuelle aurait manquée.
        - Cependant, SonarQube a permis de trouver qu'il y a une quantité surprenante de blocs de lignes de codes dupliqués dans le code. Plus précisemment, SonarQube en a trouvé 410 lignes de code dupliqués juste pour le dossier /modules.
    - [x] GitHub Issues
        - Après avoir fait une analyse manuelle du code modifié, on remarque que l'agent arrive a résoudre facilement les 3 issues qui ont été trouvés dans la semaine 6-7 tout en respectant les critères et contraintes des prompts.
        - Cela voudrait dire que les prompts étaient assez claires et détaillés.
        - Cela voudrait aussi dire que les problèmes résolus étaient trop simple pour l'agent.
        - Ainsi, une prochaine étape serait de tenter de résoudre un problème plus complexe, comme l'ajout de meilleurs commentaires, avec la méthode agentique pour trouver les limites de cette méthode.
    - [x] Début de l'étude des tests
        - Sachant que les étudiants en charge du répo ont consacrés beaucoup de temps sur l'amélioration des tests, rien d'alarmant n'a été trouvé dans les tests unitaires et d'intégration étudiés pour l'instant.

### Décisions et ajustements

!!! info "Décisions"
    - Tenter de résoudre un problème complexe avec la méthode agentique pour déterminer les limites en ce qui concerne la maintenabilité du code.
    - Terminer l'analyse des tests.

## Semaine 12-13 (29 novembre - 17 décembre) Dernière semaine

### [Présentation finale](https://udemontreal-my.sharepoint.com/:p:/g/personal/mohamed_mehdi_atmani_umontreal_ca/cQqwBu8VI-j0QZgEB_0SB5_WEgUD8hxiMM42_ke1qNq8rXAKkg)

### Objectifs de la période
- Compléter l'analyse des tests
- Résoudre un problème plus complexe avec la méthode agentique

### Travail réalisé

!!! abstract "Avancement"
    - [x] Analyse des tests unitaires et d'intégration
        - Identification de 2 problèmes récurrents dans les tests unitaires et d'intégration
        - Le premier problème est sur l'utilisation inutile de la fonction intégrée de python join()
        - Le deuxième problème est sur le placement de certains fonctions de tests dans le dossier d'intégration alors qu'ils devraient être dans le dossier de tests unitaires.
    - [x] Tests de mutation
        - Identification d'un problème d'encodage qui empêche d'éxécuter les tests de mutations
        - Lors de l'éxécution des tests, le score de mutation n'est pas de 100% pour certains profils, ce qui est normal vu qu'il y a eu plusieurs commits depuis la dernière éxécution de tests de mutation en septembre
    - [] Problème complexe
        - Le problème choisi est celui de la grosse chaîne d'appels de fonction (22 appels successifs)
        - Il reste à créer un Github Issue sur ce problème et envoyer le prompt à l'agent pour voir comment il résout un problème aussi complexe

