# Intégration Continue et Déploiement Automatique

Chaque push sur la branche `main` déclenche automatiquement le **test** et le **déploiement** de l’application sur la VM.

## Pipeline GitLab CI

**Stages :**
1. `test` → analyse de code avec SonarQube.
2. `deploy` → déploiement automatique sur la VM uniquement depuis `main`.

### Étapes détaillées

**SonarQube (stage test) :**  
- Image utilisée : `sonarsource/sonar-scanner-cli`  
- Analyse du code source et remontée des métriques sur SonarQube.

**Déploiement (stage deploy) :**  
- Déclenché uniquement sur la branche `main`.  
- Préparation :
  - Configuration du proxy Maven (`setup-mvn-proxy.sh`)  
  - Installation du client SSH (`apk add openssh-client`)  
- Déploiement :
  - Compilation avec Maven (`mvn package` déjà fait avant)  
  - Copie du fichier `.war` sur la VM :  
    ```bash
    scp -o StrictHostKeyChecking=no -i $CI_SSH_KEY ./target/*.war gitlabci@192.168.75.28:/opt/tomcat/webapps/api.war
    ```
  - Redémarrage automatique du serveur Tomcat (via Tomcat auto-deploy ou script externe).

### Résultat

- La VM reçoit automatiquement la dernière version de l’application après chaque push sur `main`.  
- Les erreurs de compilation ou de qualité de code sont détectées avant le déploiement.  
- La procédure est entièrement automatisée et fiable pour l’équipe.