# Connexion à la VM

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

## Commandes utiles sur la VM

```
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