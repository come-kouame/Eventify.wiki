# Connexion à la base de données PostgreSQL sur la VM

## Prérequis

Avant de commencer, assurez-vous d’être **déjà connecté à la VM**.

## Accès à PostgreSQL

Une fois connecté à la VM, vous pouvez vous placer **n’importe où dans le système de fichiers** (avec `cd` ou sans changer de dossier).

Cela fonctionne car :

- `psql` est une **commande système**
- elle se connecte à une **base PostgreSQL via le service PostgreSQL**
- elle **ne dépend pas du dossier courant** dans lequel vous vous trouvez

Exécutez ensuite la commande suivante :

```bash
psql -U eventify_user -d eventify_db -h localhost
```

Signification des options :

-U eventify_user : utilisateur PostgreSQL

-d eventify_db : nom de la base de données

-h localhost : connexion au serveur PostgreSQL local sur la VM


Mot de passe :

Lorsque le terminal vous demande le mot de passe, entrez :
```
password
```

Remarques

Lorsque vous tapez le mot de passe, rien ne s’affiche à l’écran : c’est normal.

Si la connexion réussit, vous verrez une invite similaire à :

```
eventify_db=#
```

Cela signifie que vous êtes bien connecté à la base de données PostgreSQL.