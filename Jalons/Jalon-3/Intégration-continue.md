# Intégration Continue et Déploiement Automatique

Chaque push sur la branche `main` déclenche automatiquement la compilation et le déploiement sur la VM.

## Workflow

1. **Push sur main** → GitHub Actions (ou GitLab CI/Jenkins) détecte le changement.  
2. **Compilation et tests** → Maven build (`mvn clean package`).  
3. **Déploiement sur VM** → Build copié sur la VM via `scp`, serveur redémarré (`ssh ... systemctl restart tomcat`).  
4. **Résultat** → La VM contient toujours la dernière version stable de l’application.

## Avantages

- Déploiement automatique et fiable  
- Détection précoce des erreurs de compilation/test  
- Gain de temps pour l’équipe