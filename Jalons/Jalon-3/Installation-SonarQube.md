# Mise en place SonarQube

> **IMPORTANT : La configuration est déjà faite pour le projet.**
> Vous n'avez rien à installer ni configurer. À chaque push sur `dev` ou `main`,
> l'analyse se lance automatiquement. Vous pouvez consulter les résultats sur
> https://sonar.info.univ-lyon1.fr avec votre compte universitaire.

**Instance utilisée** : https://sonar.info.univ-lyon1.fr
*(accessible via eduroam ou VPN Lyon 1)*

---

## 1. Création d'un projet sur SonarQube
- Se connecter avec son compte universitaire
- Créer un projet avec la clé `eventify`

## 2. Générer un token
- Mon compte → **Security** → **Generate Token**
- Type : **Project Analysis Token**
- Copier le token généré (il ne sera plus affiché ensuite plus tard)

## 3. Ajouter le token dans GitLab
- **Settings** → **CI/CD** → **Variables**
- Clé : `SONAR_TOKEN`, valeur : le token, cocher **"Masked"**

## 4. Fichier `sonar-project.properties` à la racine du repo
```properties
sonar.projectKey=eventify
sonar.projectName=Eventify
sonar.sources=.
sonar.exclusions=node_modules/**,.next/**,target/**
sonar.java.binaries=.
```

## 5. Résultats
- À chaque push sur `dev` ou `main`, le pipeline tourne automatiquement
- Résultats visibles sur https://sonar.info.univ-lyon1.fr