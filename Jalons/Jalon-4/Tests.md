**Stratégie et Implémentation des Tests**

Dans le cadre du Jalon 4, nous avons mis en place une chaîne d'outillage garantissant la fiabilité de l'application. La stratégie de test repose sur des tests unitaires isolés et automatisés.

_1. Outils et Frameworks utilisés_

JUnit 5 : Framework principal pour l'écriture et l'exécution des tests.

Mockito : Librairie utilisée pour le Mocking (simulation des dépendances).

Maven (maven-surefire-plugin) : Automatisation de l'exécution des tests lors de la phase de construction du projet.

_2. Périmètre des Tests (La Couche Service)_

Nous avons fait le choix de concentrer nos tests unitaires sur la couche métier (Service). C'est ici que résident les règles critiques de notre application (Eventify). Actuellement, la suite compte 30 tests unitaires couvrant 100% de notre logique de service :

UtilisateurService : Validation des inscriptions (anti-doublon), authentification (hachage BCrypt), et attribution des rôles.

ParticipationService : Règles d'inscription aux événements (blocage des doubles inscriptions, vérification stricte du nombre de places disponibles).

EvenementService, RoleService, MessageService : Validation des flux de données et des permissions.

_3. Stratégie d'Isolation (Mocking)_

Pour garantir la rapidité de la CI et l'indépendance de la base de données, nous utilisons une approche stricte d'isolation :

Mock des Repositories JPA : La base de données réelle n'est jamais touchée. Les retours de la BDD sont simulés via Mockito.when(...).

Mock du contexte Web : Les objets HttpServletRequest et HttpSession sont simulés pour tester la gestion des sessions utilisateurs sans nécessiter le lancement d'un serveur Tomcat.

_4. Intégration Continue (CI)_

La suite de tests est totalement intégrée à notre pipeline CI/CD sur GitLab :

À chaque push ou Merge Request, la commande mvn test est exécutée automatiquement par le runner.
Garde-fou : Si un développeur introduit une régression (par exemple, supprimer la vérification des places restantes pour un événement), le test unitaire associé échoue, ce qui bloque immédiatement le déploiement. Cela garantit une branche main toujours fonctionnelle.