

***

# Stratégie, Implémentation et Gestion des Tests

Dans le cadre du projet Eventify, nous avons mis en place une chaîne d'outillage garantissant la fiabilité de l'application. La stratégie globale repose sur des tests automatisés couplés à des processus de validation rigoureux.

## 1. Outils et Frameworks utilisés
* **JUnit 5** : Framework principal pour l'écriture et l'exécution des tests en Java.
* **Mockito** : Librairie utilisée pour le *Mocking* (simulation du comportement des dépendances complexes).
* **Maven (`maven-surefire-plugin`)** : Outil d'automatisation de l'exécution des tests lors de la phase de construction (build) du projet.
* **Jacoco** : Plugin de mesure et de génération de rapports sur la couverture de code (Code Coverage).

## 2. Périmètre des Tests (La Couche Service)
Nous avons fait le choix de concentrer nos tests unitaires sur la couche métier (`Service`). C'est ici que résident les règles critiques de notre application. Actuellement, la suite compte plus de **30 tests unitaires** couvrant 100% de notre logique de service :
* **UtilisateurService** : Validation des inscriptions (anti-doublon), authentification (hachage BCrypt), et attribution des rôles.
* **ParticipationService** : Règles d'inscription aux événements (blocage des doubles inscriptions, vérification stricte du nombre de places disponibles).
* **EvenementService, RoleService, MessageService** : Validation des flux de données et des permissions d'accès.

## 3. Stratégie d'Isolation (Mocking)
Pour garantir la rapidité de l'Intégration Continue et l'indépendance vis-à-vis de la base de données, nous utilisons une approche stricte d'isolation :
* **Mock des Repositories JPA** : La base de données réelle n'est jamais touchée durant les tests. Les retours de la BDD sont simulés via `Mockito.when(...)`.
* **Mock du contexte Web** : Les objets `HttpServletRequest` et `HttpSession` sont simulés pour tester la gestion des sessions sans nécessiter le lancement d'un serveur Tomcat.

## 4. Intégration Continue (CI) et Processus Automatisés
La suite de tests est totalement intégrée à notre pipeline CI/CD automatisée sur GitLab :
* **Validation continue :** À chaque *push* ou *Merge Request*, un GitLab Runner exécute automatiquement la commande `mvn clean test`.
* **Garde-fou anti-régression :** Si un développeur casse une règle métier (par exemple, supprimer la vérification des places restantes pour un événement), le test unitaire associé échoue, ce qui bloque immédiatement le déploiement. Cela garantit une branche `main` toujours fonctionnelle.
* **Analyse de la qualité :** Le plugin *Jacoco* génère automatiquement des rapports pour que l'équipe identifie visuellement les "zones d'ombres" (lignes de code non couvertes par les tests).

## 5. Gestion de l'équipe : Qui écrit et qui teste ?
L'organisation de notre équipe pour la gestion de la qualité repose sur une responsabilisation partagée :
* **Développement accompagné par les tests :** Le développeur en charge d'une fonctionnalité (ex: création du *ParticipationService*) est celui qui rédige les tests unitaires associés pour prouver que son code fonctionne.
* **Revue de code (Code Review) :** Avant de fusionner du code vers la branche principale (`dev` ou `main`), les autres membres de l'équipe s'assurent que la pipeline CI est au vert et que les tests n'ont pas été artificiellement désactivés.
* **Gestion des conflits (Merge Conflicts) :** Lorsqu'un développeur modifie la signature d'une méthode métier (ex: ajout d'un nouveau Repository dans un constructeur), l'équipe s'engage à mettre à jour les fichiers de tests (les "Mocks") correspondants en parallèle pour conserver un build fonctionnel.

## 6. Rapports des tests utilisateurs (UAT)
En complément de la validation automatique, l'application a fait l'objet de tests manuels d'acceptation (tests utilisateurs) pour vérifier l'expérience réelle et valider le comportement global du système :
* **Tests de navigation croisée :** Différents membres de l'équipe ont simulé des parcours multi-rôles (ex: Le compte A crée un événement en tant qu'Organisateur, le compte B se connecte et tente de s'y inscrire).
* **Feedback et Correction :** Ces tests manuels, réalisés via notre interface et Postman, ont permis de valider que la logique de notre API (gestion des sessions serveur, renvoi des bons codes HTTP 401/409, validation des inscriptions) se traduisait de manière fluide pour l'utilisateur final.