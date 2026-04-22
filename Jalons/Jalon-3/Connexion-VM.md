# 1 - Connexion à la VM

## Prérequis

Avant de commencer, assurez-vous d’avoir :

- Un terminal :
  - **Windows** : Git Bash ou PowerShell
  - **Linux / macOS** : Terminal
- Votre **clé personnelle** téléchargée depuis **TOMUSS**
  - Attention : **ne pas utiliser la clé GitLab CI**

## Connexion à la VM

Dans votre terminal, exécutez la commande suivante :

```bash
ssh -i chemin/vers/votre/cle p2xxxxxx@192.168.75.28
```

Lors de la première connexion, il est possible que le message suivant apparaisse :

```
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Dans ce cas, tapez :

```
yes
```
# 2 - Déploiement du Frontend Next.js sur la VM

Le frontend Eventify est développé en Next. L'objectif est de le déployer automatiquement sur la VM (`192.168.75.28`) à chaque push sur Git, via le pipeline CI/CD GitLab.(La VM est un environnement de production, elle ne doit pas servir à faire tourner des builds lourds.)

---

## Architecture mise en place

```
1 - Push sur Git declenche : 
GitLab CI/CD (serveurs GitLab)
   - npm install
   - npm run build
   - scp : envoi des fichiers compilés sur la VM
   - ssh : redémarrage du service
VM (192.168.75.28)
   - systemd lance Next.js (port 3000)
   - nginx redirige le port 80 vers 3000
Le frontend est accessible via http://192.168.75.28 
```
---
## Prérequis

- Être connecté à la VM en SSH
- Avoir accès à `sudo` sur la VM
- Avoir la variable `CI_SSH_KEY` configurée dans GitLab CI/CD

---

## Étapes de configuration (Aleardy done)

### 1. Installer Node.js 20 sur la VM
Next.js 16 nécessite Node.js >= 20 pour cela : 

```bash
sudo apt install -y ca-certificates curl
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node --version  # doit afficher v20.x.x
```

### 2. Créer le dossier de déploiement

```bash
sudo mkdir -p /opt/frontend
sudo chown gitlabci:gitlabci /opt/frontend
```

Le dossier appartient à `gitlabci` car c'est le compte utilisé par le pipeline CI/CD pour déposer les fichiers.

### 3. Créer le service systemd

```bash
sudo nano /etc/systemd/system/frontend.service
```

Contenu du fichier :

```ini
[Unit]
Description=Eventify Frontend Next.js
After=network.target

[Service]
Type=simple
User=gitlabci
WorkingDirectory=/opt/frontend
ExecStart=/usr/bin/npm start
Restart=on-failure
Environment=PORT=3000
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

Activer le service :

```bash
sudo systemctl daemon-reload
sudo systemctl enable frontend
```

### 4. Autoriser gitlabci à redémarrer le service sans mot de passe

```bash
sudo visudo
```

Ajouter à la fin du fichier :

```
gitlabci ALL=(ALL) NOPASSWD: /bin/systemctl restart frontend
```

### 5. Configurer nginx comme reverse proxy

nginx est déjà installé sur la VM. Il permet d'accéder au frontend via le port 80 (port standard HTTP) au lieu du port 3000 qui est bloqué par le réseau de l'université.

```bash
sudo nano /etc/nginx/sites-available/frontend
```

Contenu :

```nginx
server {
    listen 80;
    server_name 192.168.75.28;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

Activer la configuration :

```bash
sudo ln -s /etc/nginx/sites-available/frontend /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## Configuration CI/CD

Le fichier `.gitlab-ci.yml` a été mis à jour avec un nouveau job `deploy-front` :

```yaml
deploy-front:
  stage: deploy
  image: node:20-alpine
  before_script:
    - chmod 400 $CI_SSH_KEY
    - apk add openssh-client
  script:
    - cd frontend
    - npm ci
    - npm run build
    - scp -o StrictHostKeyChecking=no -i $CI_SSH_KEY -r .next package.json package-lock.json gitlabci@192.168.75.28:/opt/frontend/
    - ssh -o StrictHostKeyChecking=no -i $CI_SSH_KEY gitlabci@192.168.75.28 "cd /opt/frontend && npm install --omit=dev && sudo systemctl restart frontend"
```

**Ce que fait ce job :**
1. Utilise une image Node.js 20
2. Installe les dépendances (`npm ci`)
3. Build le frontend (`npm run build`) — génère le dossier `.next`
4. Envoie les fichiers compilés sur la VM via `scp`
5. Se connecte en SSH et redémarre le service `frontend`

---

## Bugs rencontrés et solutions
### Bug 4 — Node.js 18 incompatible avec Next.js 16
**Erreur :** `npm WARN EBADENGINE Unsupported engine next@16.1.6 required node >=20.9.0`  
**Cause :** Le Node.js 18 installé au début est incompatible.  
**Solution :** Mise à jour vers Node.js 20 via nodesource.

### Bug 5 — `sudo systemctl restart frontend` refusé dans le pipeline
**Erreur :** `sudo: a terminal is required to read the password`  
**Cause :** Le pipeline ne peut pas saisir de mot de passe interactivement.  
**Solution :** Ajout d'une règle `NOPASSWD` dans `/etc/sudoers` pour `gitlabci`.

### Bug 6 — Port 3000 inaccessible depuis l'extérieur
**Erreur :** `ERR_CONNECTION_TIMED_OUT` sur `http://192.168.75.28:3000`  
**Cause :** Le port 3000 était bloqué car port non standard.  
**Solution :** Configuration de nginx comme reverse proxy sur le port 80.

---
## Accès
Frontend Next.js | http://192.168.75.28 |
---

## Commandes utiles sur la VM

```bash
# Statut du frontend
sudo systemctl status frontend

# Redémarrer le frontend
sudo systemctl restart frontend

# Voir les logs du frontend
journalctl -u frontend -f

# Statut de nginx
sudo systemctl status nginx

# Statut de Tomcat (backend)
sudo systemctl status tomcat
```