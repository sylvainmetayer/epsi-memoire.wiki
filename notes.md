# Problématique

> Comment l'automatisation peut permettre de réduire les erreurs humaines dans la mise en oeuvre d'une application ?

## Notes diverses

scalabilité déploiemnt infra ... A la carte, je choisis un peu ce que je veux
Avec blabla du développement a l'intégration continue, le reporting de bug automatique, ....

> Idée : comment l'automatisation peut permettre de réduire les erreurs humaines dans le processus de développement/dans la chaine d'instrialisation  dans la mise en oeyvre d'une nouvelle solution en production ?

## Idées selon le document national

- 1.1 – Management des S.I

    - Identifier et analyser les besoins de l’entreprise au niveau organisationnel et système d’information
    - Elaborer un schéma directeur à partir d’orientations stratégiques
        > L'automatisation peut permettre de relancer rapidement une activité défaillante (SLA / PRA / PCA)
    - Mettre en oeuvre des composants de management des processus (Business Process Management) en utilisant un
    logiciel de pilotage des gestions des flux
    - Modéliser et cartographier les processus métier en utilisant une méthode
    - Assurer la confidentialité et l’intégrité des échanges en utilisant les outils de cryptographie et les certificats tiers de confiance
    - Elaborer une politique de sécurité pour l’utilisation des outils nomades tels que les smartphones, tablettes
    - Mettre en oeuvre une politique de sécurité en utilisant des normes telles ISO27000

- 1.2 – Management des Ressource

    - Superviser et piloter une équipe projet
        > Je suis moi même une équipe, je suis mon propre chef, je travaille en autonomie et je détermine les tâches à prioriser, estimation des tâches, ... 
    - Coordonner une équipe projet et intégrer la culture managériale de l’entreprise pour la faire partager
    - Identifier les leviers d’économie à actionner pour améliorer les processus Qualité
    - Elaborer des propositions d’amélioration de la Qualité en s’appuyant sur les principes du Lean Management
    - Utiliser de façon adéquate un contrat de services en relation avec un prestataire informatique
    - Identifier les tactiques et stratégies pour choisir un prestataire tout en évaluant les risques pour l’entreprise

- 1.3 – Ethique & Evolution du S.I.

    - Déterminer les indicateurs green IT pour les utiliser dans la gestion informatique quotidienne
    - Evaluer les impacts des solutions informatiques en termes de responsabilités sociales et écologiques
    - Evaluer les impacts au sein du S.I. des solutions innovatrices proposées
        > Métrique - KPI - temps de déploiement / nombre d'incident / uptime / Nombre de build KO / Nombre de build OK ... permettent de définir l'impact des services mis en place sur le S.I
    - Rechercher et proposer des solutions innovatrices pour anticiper les évolutions et attentes de son secteur d’activité

- 1.4 – Stratégie financière : 

    > Le fait d'automatiser des processus permet de gagner du temps, et par conséquent de l'argent et de consacrer ses efforts à d'autres taches qui peuvent apporter de la valeur métier. 

    > Le coût horaire libéré, calculer à partir de combien de temps il est rentable. 
    > - Par exemple, une tache à 3000€ qu'on automatise et qui ne coute plus que 300€ est rentable en 10 semaines.


    - Lire et interpréter les indicateurs financiers d’un tableau de bord pour piloter son activité
    - Analyser un bilan et un compte de résultats pour mettre en place des indicateurs financiers

- 2.1 – Management de Projet

    - Participer à la rédaction du cahier des charges d’un service à produire
    - Mettre en place une structure projet adéquate en analysant les besoins utilisateurs
    - Conduire un projet dans un contexte de forte contrainte de temps et produire les documents de suivi de son avancement
    - Planifier un portefeuille de projets pour en assurer la coordination et les interdépendances
    - Participer à la présentation du cahier des charges d’un service à produire
    - Extraire et traiter l'information pertinente vers les publics ciblés

- 2.2 – Méthode de Gestion de Projet

    - Gérer un projet en utilisant les principes de l’agilité de la méthode SCRUM
    - Mettre en place des indicateurs de mesure propres aux méthodes agiles

- 3.1 – Gestion des données

    - Concevoir et utiliser la rétro-conception des bases de données
        > Développement avec des CMS qui utilisent des bases de données (MySQL) / Projet Symfony + MySQL. 
    - Interroger une base de données au sein d’un système de gestion de bases de données client-serveur en utilisant le langage SQL
    - Maintenir et réutiliser du code au sein d’une base de données en développant des procédures stockées
    - Déployer et administrer une base de données
        > Automatisation de la création de la base de données (projet club sportif) et de la restauration des données
    - Utiliser une méthode de sauvegarde et de restauration d’une base de données appropriée
        > mysqldump + import lors de la restauration
    - Sécuriser une base de données en utilisant le langage SQL du Système de Gestion de Bases de données
        > injection sql, reqûetes préparée / pdo 

- 3.2 – Business Intelligence

    - Définir une architecture Business Intelligence
    - Modéliser un entrepôt de données en structurant différentes sources hétérogènes pour en faire une source homogène
    - Modéliser un datamart
    - Extraire des connaissances (Data Mining)
    - Assurer la qualité des données en utilisant les outils de gestion de la Qualité de données (Data Quality Management)

- Bloc 4 – Etudes & Développement

    - Développer des composants logiciels en environnement objet
        > Drupal 8 / Symfony 
    - Développer et déployer des solutions applicatives mobiles
    - Développer des solutions applicatives pour systèmes embarqués
    - Réaliser des tests unitaires en utilisant des règles d’erreur et exceptions
        > Tests automatisés unitaires (phpunit) permettant à la plateforme d'intégration continue de vérifier la conformité du code par rapport aux attentes métier.
    - Concevoir et exécuter des procédures de tests systématiques
        > Intégration dans gitlab-ci / jenkins
    - Gérer l'Intégration continue en utilisant des outils d’intégration
        > Intégration dans gitlab-ci / jenkins
    - Elaborer des documents techniques décrivant un produit, un service ou une application
        > Rédaction de SFD
    - Elaborer des modèles pour des publications techniques partagées

- Bloc 5 – Infrastructure Systèmes & Réseaux

    - Mettre à disposition une architecture système utilisant un environnement Unix ou Windows
    - Concevoir l’infrastructure d’une plateforme de virtualisation en utilisant des technologies d’hyper virtualisation
        > Docker 
    - Mettre en oeuvre une architecture réseaux utilisant les techniques de redondances et d’interconnexion réseaux
    - Maintenir en Conditions Opérationnelles en utilisant un logiciel de gestion de la haute disponibilité
    - Mettre en oeuvre et suivre un projet de gestion des identités et des accès (Identity Access Management – IAM)
    - Mettre en oeuvre des dispositifs de surveillance et d’analyse de données en temps réel
        > Monitoring : monit pour monitorer l'état d'application ? (perso)
    - Définir une politique de qualité de services informatiques en utilisant les normes et référentiels

- Bloc 6 – Management & Conseil ERP 

    > Facteur humaiin : Le temps libéré par l'automatisation des tâches peut permettre de souder les liens d'une équipe et d'améliorer les relations de cette dernière. Cela libère du temps pour du team building par exemple.
    > - Un sujet technique qui rapproche en terme d'humain

    - Mettre en place une structure projet adéquate comprenant la maitrise d’ouvrage (MOA), la maitrise d’œuvre (MOE) tout en analysant les besoins utilisateurs
    - Conduire un projet dans un contexte de forte contrainte de temps et produire les documents de suivi de son avancement
    - Analyser et déterminer les besoins métier utilisateurs pour mettre en place une solution ERP
    - Piloter le changement lors du déploiement d’une solution ERP
    - Identifier, évaluer et gérer les risques liés à l’implémentation d’un ERP
    - Développer une solution ERP via le paramétrage en utilisant un progiciel

## Autres

### Technique

- Parler de l'automatisation technique et de comment l'organisation projet doit évoluer lorsqu'elle est mise en oeuvre ? 
> Comment faire en sorte que ça marche dans la durée ? Des controles / supervisons périodique afin de checker que tout va bien. 

- Workflow : savoir ce qui est automatisé, comment c'est mis en oeuvre ,documentation des outils, ...
> Faire en sorte que l'automatisation ne casse pas et que l'on en tire quelques chose, que l'on soit nouvel arrivant sur le projet, ou développeur déjà présent sur le projet. 

- Scalabilité : Docker / provisionner de nouveaux serveurs rapidement avec Ansible par exemple.

- Déploiement : chaine de déploiement (dev/test/inte/preprod/prod) avec chacune ses spécificités 

    > Exemple : 
    > - en dev, on souhaite des logs direct dans la console, en prod on les mets dans un fichier de log. 
    > - en dev, on veut le mode debug, en prod on le désactive.

- Reporting de bug

- chaine d'erreur au plus court (retrouver image xdcd sur le temps pour automatiser une tache)

- différence entre intégration continue et tests unitaire (image du lavabo + séchoir à mains côte à côte). Les test unitaires vont tester la cohérence d'une partie du système tandis que l'intégration va tester la cohérence de l'échange entre divers systèmes / fonctions.

- historique (déploiement manuel, script expect, outil de déploiement, ...)

### Sécurité

- Gestion des tokens, gestion des comptes.
- Un compte admin ou plusieurs sous compte avec des droits limités ? En cas d'intrusion, un attaquant a moins de chance de corrompre tout le système.
- Infra : restricition d'accès (htaccess / firewall / ..?)

