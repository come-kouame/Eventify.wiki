#  Procédure de Build (Construction)

Le cycle de vie du projet est entièrement standardisé grâce à **Maven**.

## 1. Prérequis
Pour compiler et construire l'application, l'environnement doit disposer de :
* **Java Development Kit (JDK) 21**
* **Maven 3.x**

## 2. Commandes de Build
La construction du projet se déroule dans le terminal, à la racine du dossier contenant le fichier `pom.xml`.

* **Nettoyer le projet :**
  ```bash
  mvn clean

_Supprime le dossier target/ et efface les anciennes compilations._

* **Compiler et Tester :**
  ```bash
  mvn test

_Compile les fichiers source Java et exécute automatiquement la suite de tests unitaires (JUnit/Mockito). Si un test échoue, le build s'arrête en erreur (BUILD FAILURE)._

* **Générer le livrable (Packaging) :**
  ```bash
  mvn package

_Exécute les tests, puis empaquète l'application sous forme de fichier .war (Web Application Archive) dans le dossier target/. Ce fichier est le livrable final prêt à être déployé sur un serveur d'application Tomcat._

## 3. Automatisation (Intégration Continue)

Dans le cadre de l'Intégration Continue (CI) sur GitLab, ces étapes de build sont automatisées. Le fichier de configuration de la CI demande à un GitLab Runner de télécharger l'image Java 21, puis d'exécuter mvn clean test à chaque nouveau commit pour s'assurer de la stabilité du code avant toute fusion sur la branche principale.








