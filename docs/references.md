---
title: Travail réalisé
---

<style>
    @media screen and (min-width: 76em) {
        .md-sidebar--primary {
            display: none !important;
        }
    }
</style>

# Références

## Références

### Articles scientifiques sur le code développé par un agent IA

#### Yue, Nikolaos, Peter - AI-Generated Smells: An Analysis of Code and Architecture in LLM-and Agent-Driven Development

>https://arxiv.org/html/2605.02741

Cet article a servi à mieux comprendre les problèmes de qualité structurelle et architecturale pouvant apparaître dans du code généré par des LLM et des agents autonomes. Les auteurs se concentrent sur les code smells, sur la complexité et au couplage du code généré. Leur étude montre que le fait qu'un logiciel soit fonctionnel ne garantit pas sa qualité structurelle ou sa maintenabilité.

#### Alfred, Marcia, Glaucia, Fabio, Wesley - Is LLM-Generated Code More Maintainable & Reliable than Human-Written Code?

> https://arxiv.org/abs/2508.00700

Cet article a servi à mieux comprendre comment évaluer et comparer la qualité du code généré par des LLM. Les auteurs étudient des caractéristiques telles que la maintenabilité et la fiabilité, en utilisant SonarQube pour analyser différents ensembles de code généré par des LLM et du code écrit par des humains. Leur étude montre le fait que les résultats peuvent varier selon la compléxité des tâches et que du code généré peut avoir des problèmes structurels.


#### Yuntong,  Zhiyuan, Imam, Haifeng, Ridwan, Abhik - Code Review Agent Benchmark

> https://arxiv.org/abs/2603.23448

Cet article a servi à mieux comprendre les limites des agents d'IA dans la revue de code. Les auteurs proposent le jeu de données c-CRAB pour évaluer la capacité d'agents de revue de code à identifier des problèmes dans des pull requests. Ce qu'ils remarquent c'est que les systèmes de code review automatiques résoudent une fraction des problèmes identifiés dans le benchmark. Ce résultat relève de la limitation d'un système de code review automatique courant.   

### Articles scientifiques sur la revue de code

#### George David Apostolidis - Evaluation of Python code quality using multiple source code analyzers

>George David Apostolidis. Evaluation of Python code quality using multiple source code analyzers. 2023. ResearchGate.

Cette thèse a servi à mieux comprendre les différents outils d'analyse de revue de code pour Python. Cela a permis de déterminer les outils qui seront utiles à la revue de code de FinScope.

#### Bacchelli et Bird — Expectations, Outcomes, and Challenges of Modern Code Review

> Bacchelli, A. et Bird, C. Expectations, Outcomes, and Challenges of Modern Code Review. Proceedings of the International Conference on Software Engineering (ICSE), 2013. IEEE.
Microsoft Research

Cet article a servi à mieux comprendre le rôle de la revue de code moderne. Les auteurs montrent que, bien que la détection de défauts constitue une motivation importante, les revues de code amènent aussi d'autres bénéfices, comme le transfert de connaissances et l'amélioration de la compréhension du code. Cette étude a contribué à orienter le projet vers une revue qui ne se limite pas à la recherche de bugs, mais qui examine également la conception, la maintenabilité et la compréhension du logiciel.

#### Mäntylä et Lassenius — What Types of Defects Are Really Discovered in Code Reviews?

> Mäntylä, M. V. et Lassenius, C. What Types of Defects Are Really Discovered in Code Reviews? IEEE Transactions on Software Engineering, vol. 35, no. 3, 2009, pp. 430–448.
Référence — Aalto University

Ce papier a servi à mieux comprendre que les commentaires en lien avec la lisibilité, les bugs et la maintenabilité ont un plus grand pourcentage de résolution que ceux de l'architecture et la conception du code. 

#### Rigby et Bird — Convergent Contemporary Software Peer Review Practices

> Rigby, P. C. et Bird, C. Convergent Contemporary Software Peer Review Practices. Proceedings of the 2013 9th Joint Meeting on Foundations of Software Engineering (ESEC/FSE), 2013. ACM.
Microsoft Research

Cet article a servi à approfondir la compréhension des pratiques générales de ceux qui font de la revue de code dans un contexte industriel et open source. 

### Ressources méthodologiques pour la revue de code

#### Google Engineering Practices — Code Review

> Google. Google Engineering Practices — Code Review.
[Google Engineering Practices](https://google.github.io/eng-practices/review/reviewer/looking-for.html)

### Sécurité

#### OWASP — Secure Code Review Cheat Sheet

> OWASP. Secure Code Review Cheat Sheet. [OWASP Cheat Sheet Series](https://github.com/OWASP/www-project-code-review-guide).

Cette ressource est utilisée pour structurer l'analyse de sécurité de FinScope. Elle fournit notamment des recommandations concernant l'architecture, les points d'entrée, la validation des données, l'authentification, l'autorisation, les flux de données, la logique métier, la gestion des erreurs et la configuration. Elle sert également à identifier les aspects qui nécessitent une vérification manuelle en complément des outils automatisés.

### Documentation du projet FinScope

#### FinScope — dépôt GitHub

> Syriani, E. et collaborateurs. FinScope. GitHub. https://github.com/esyriani/FinScope

#### Développement assisté par l'intelligence artificielle

> OpenAI — Codex

#### Outils d'analyse

Pyan3 et GraphViz

> https://github.com/Technologicat/pyan
> https://graphviz.org/

GraphViz est utilisé conjointement avec Pyan3 pour générer des diagrammes à partir des fichiers .dot, permettant de visualiser plus facilement la structure et les dépendances du projet.

Code Quality Analyser (PyExamine) 

> https://github.com/KarthikShivasankar/python_smells_detector

PyExamine est utilisé pour analyser statiquement le code Python de FinScope et détecter différents types de problèmes de qualité. L'outil cherche des code smells, des architectural smells et des structural smells.

Ruff

> Astral. Ruff — An extremely fast Python linter and code formatter.
[Documentation Ruff](https://docs.astral.sh/ruff/)

Ruff est utilisé pour effectuer une partie de l'analyse statique du code Python.

Mypy

> Mypy Project. Mypy — Optional Static Typing for Python.
[Documentation Mypy](https://mypy.readthedocs.io/)

Mypy est utilisé pour analyser statiquement le typage du code Python.

Bandit

> PyCQA. Bandit — Security oriented static analyser for Python.
[Documentation Bandit](https://bandit.readthedocs.io/)

Bandit est utilisé pour rechercher automatiquement certaines constructions potentiellement dangereuses dans le code Python.