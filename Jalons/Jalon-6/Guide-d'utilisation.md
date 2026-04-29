---

# Guide d'Utilisation - Eventify API

Bienvenue dans le guide d'utilisation d'**Eventify**, la plateforme de gestion et de participation à des événements. Ce guide vous expliquera comment lancer l'API et comprendre les parcours utilisateurs principaux.

## 1. Démarrage de l'application (Local)

Pour exécuter l'API Eventify sur votre machine locale, suivez ces étapes :

1. Assurez-vous d'avoir une base de données PostgreSQL active (ou d'avoir configuré le fichier `application.properties` en fonction de votre environnement).
2. Ouvrez un terminal à la racine du projet (`eventify-api`).
3. Lancez l'application via Maven :

   ```bash
   mvn spring-boot:run
   ```
4. L'API sera alors accessible par défaut à l'adresse locale : `http://localhost:8080`.

## 2. Démarrage du Front (Local)

Pour exécuter le Front sur votre machine locale, suivez ces étapes :

1. Depuis la racine du projet, allez dans le dossier `frontend`.
2. Assurez vous de bien run l'API en local, ou que la VM contenant l'API tourne bien.
3. lancez l'application :

   ```bash
   npm run dev
   ```
4. Le site sera alors accessible par défaut à l'adresse locale : `http://localhost:3000`.

## 3. Les Rôles Utilisateurs

L'API gère différents niveaux de privilèges pour garantir la sécurité des actions :

* :bust_in_silhouette: **Utilisateur (Client) :** Peut créer un compte, se connecter, consulter la liste des événements validés, et s'inscrire à un événement (dans la limite des places disponibles).
* :circus_tent: **Organisateur :** Possède les droits d'un Utilisateur classique, mais peut également proposer et gérer ses propres événements (dates, prix, nombre de places).
* :shield: **Administrateur :** Le rôle suprême. Il a le pouvoir de valider ou refuser les événements créés par les organisateurs, et de modérer la plateforme.

## 4. Scénarios d'utilisation classiques

Voici les flux (workflows) principaux gérés par l'API :

### A. Création de compte et Authentification

1. L'utilisateur envoie ses informations personnelles (Nom, Email, Mot de passe) au service de création de compte. L'API vérifie que l'email n'existe pas déjà et hache le mot de passe de façon sécurisée (BCrypt).
2. L'utilisateur utilise la route de **Login**. L'API vérifie les identifiants et ouvre une **Session** (`HttpSession`) qui le maintiendra connecté.
3. Il peut se déconnecter à tout moment via la route de **Logout**, qui détruira sa session.

### B. Gestion et Inscription à un Événement

1. L'utilisateur parcourt la liste des événements disponibles (récupérés depuis l'API, avec la date, le lieu et les places restantes).
2. Il choisit de s'inscrire à un événement.
3. **Contrôle de l'API :** L'API vérifie automatiquement deux choses :
   * L'utilisateur n'est pas déjà inscrit à cet événement.
   * L'événement n'est pas complet (`places vendues < places totales`).
4. Si les conditions sont remplies, l'inscription est validée et le compteur de places de l'événement est mis à jour en temps réel.

### C. Évolution d'un compte

Si un utilisateur souhaite devenir Organisateur ou Administrateur, une action spécifique sur l'API (via les méthodes d'attribution de rôles) mettra à jour son compte en lui liant de nouvelles permissions, lui ouvrant ainsi accès à la création ou à la modération d'événements.

---