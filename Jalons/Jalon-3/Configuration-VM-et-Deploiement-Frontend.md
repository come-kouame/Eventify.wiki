---
title: Configuration VM et Déploiement Frontend
---
# Déploiement du Frontend Next.js sur la VM

Le frontend Eventify est développé en Next. L'objectif est de le déployer automatiquement sur la VM (`192.168.75.28`) à chaque push sur Git, via le pipeline CI/CD GitLab.(La VM est un environnement de production, elle ne doit pas servir à faire tourner des builds lourds.)

---

## Architecture mise en place
- Push sur Git déclenche : 

a)- GitLab CI/CD (serveurs GitLab)
- npm install
- npm run build
- scp : envoi des fichiers compilés sur la VM
- ssh : redémarrage du service

b)- VM (192.168.75.28)
   - systemd lance Next.js (port 3000)
   - nginx redirige le port 80 vers 3000 

Le frontend est accessible via http://192.168.75.28 

## Prérequis

- Être connecté à la VM en SSH
- Avoir accès à `sudo` sur la VM
- Avoir la variable `CI_SSH_KEY` configurée dans GitLab CI/CD

## Étapes de configuration (Aleardy done)

### 1. Installer Node.js 20 sur la VM
Next.js 16 nécessite Node.js >= 20 pour cela : 

```
sudo apt install -y ca-certificates curl
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node --version
```

### 2. Créer le dossier de déploiement

```
sudo mkdir -p /opt/frontend
sudo chown gitlabci:gitlabci /opt/frontend
```

Le dossier appartient à `gitlabci` user de pipeline CI/CD pour déposer les fichiers.

### 3. Créer le service systemd

```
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

```
sudo systemctl daemon-reload
sudo systemctl enable frontend
```

### 4. Autoriser gitlabci à redémarrer le service sans mot de passe

```
sudo visudo
```

Ajouter à la fin du fichier :

```
gitlabci ALL=(ALL) NOPASSWD: /bin/systemctl restart frontend
```

### 5. Configurer nginx comme reverse proxy

nginx est déjà installé sur la VM. Il permet d'accéder au frontend via le port 80 (port standard HTTP) au lieu du port 3000 qui bloque.

```
sudo nano /etc/nginx/sites-available/https.conf
```

[Fichiers de configuration](https://forge.univ-lyon1.fr/mif10-g16-2025-2026/mif10-g16-2025-2026-eventify/-/wikis/Jalons/Jalon-3/Configuration-VM-et-Deploiement-Frontend/Fichiers-de-configuration-VM)

Activer la configuration :

```
sudo ln -s /etc/nginx/sites-available/https.conf /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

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
```
Frontend Next.js via https://192.168.75.28 
```
---
