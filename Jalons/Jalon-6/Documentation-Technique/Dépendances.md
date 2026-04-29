# Dépendances du Projet

L'API **Eventify** est construite sur l'écosystème **Java 21** et le framework **Spring Boot (v3.5.12)**. La gestion des dépendances est assurée par Maven (`pom.xml`).

## 1. Dépendances Cœur (Core & Web)
* **`spring-boot-starter-web`** : Permet la création d'API RESTful (utilise Spring MVC) et intègre un serveur web.
* **`spring-boot-starter-security`** : Gère la sécurité de l'application (authentification, hachage des mots de passe avec BCrypt, et la protection des routes).
* **`spring-boot-starter-tomcat`** (scope `provided`) : Serveur web embarqué, configuré pour pouvoir générer une archive `.war` déployable sur un serveur distant.

## 2. Dépendances Données (Database)
* **`spring-boot-starter-data-jpa`** : Permet l'interaction avec la base de données via la norme JPA/Hibernate. Simplifie la création de requêtes via des *Repositories* (ex: `UtilisateurRepository`).
* **`postgresql`** (scope `runtime`) : Le driver officiel PostgreSQL, qui permet à l'application Java de dialoguer avec la base de données relationnelle en production.

## 3. Dépendances Frontend
* **`npm`** : Gère les paquets pour JavaScript. Il permet de compiler et lancer le projet. Il permet aussi d'installer les autres dépendances.
* **`next`** : Le framework de react que nous utilisons dans l'entièreté du front (affichage, gestion des requêtes...).
* **`tailwindcss`** : Framework utility-first compatible avec react qui permet de designer de manière fluide et rapide.


## 4. Utilitaires et Tests
* **`lombok`** : Librairie de génération de code automatique (getters, setters, constructeurs) lors de la compilation, permettant d'alléger considérablement le code source.
* **`spring-boot-starter-test`** (scope `test`) : Inclut les frameworks de tests comme JUnit 5 et Mockito. Ces librairies ne sont pas incluses dans la version finale du projet, uniquement lors des phases de développement et de CI.
* **`jacoco-maven-plugin`** : Plugin Maven générant des rapports de couverture de code (Code Coverage) pour s'assurer que les tests valident bien l'ensemble du projet.
