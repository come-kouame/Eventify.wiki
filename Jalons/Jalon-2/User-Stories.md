---
title: User Stories
---
En tant que visiteur, 
je veux voir la liste des événements validés, 
afin de m'informer sur leurs dates et lieux.
Critères d'acceptation :

- Chaque événement affiche : nom, date, lieu, prix
- Seuls les événements validés par un admin sont visibles
- Les événements sont triés par date (le plus proche en premier)
- Je peux cliquer sur un événement pour voir sa page détaillée
- Accessible sans être connecté



En tant que visiteur, 
je veux créer un compte, 
afin d'accéder aux fonctionnalités avancées du site.
Critères d'acceptation :

- Le formulaire demande : nom, prénom, email, mot de passe
- L'email doit être unique (pas déjà utilisé)
- Le mot de passe doit faire au moins 8 caractères
- Après inscription, je suis automatiquement connecté
- Mon rôle par défaut est "membre"



En tant qu'utilisateur inscrit, 
je veux me connecter, 
afin d'accéder à mon compte.
Critères d'acceptation :

- Je me connecte avec email + mot de passe
- En cas d'erreur, le message ne précise pas lequel des deux est faux (sécurité)
- Après connexion, je suis redirigé vers la liste des événements



En tant qu'utilisateur connecté, 
je veux rejoindre un événement, 
afin d'y participer.
Critères d'acceptation :

- Je dois être connecté pour m'inscrire
- Je ne peux pas m'inscrire deux fois au même événement
- Je ne peux pas m'inscrire si l'événement est complet
- Je vois une confirmation après inscription
- L'événement apparaît dans "mes inscriptions"



En tant qu'utilisateur, 
je veux supprimer mon compte, 
afin de ne plus recevoir de notifications.
Critères d'acceptation :

- Le système demande une confirmation avant suppression
- Toutes mes inscriptions aux événements sont supprimées
- Je suis déconnecté immédiatement après suppression
- Il m'est impossible de me reconnecter avec cet email ensuite



En tant qu'organisateur, 
je veux proposer un événement, 
afin de le rendre disponible sur le site.
Critères d'acceptation :

- Le formulaire contient : nom, description, lieu, date, prix, nombre max de participants
- La date doit être dans le futur
- L'événement est créé avec le statut "en attente de validation"
- L'événement n'est pas visible publiquement tant qu'il n'est pas validé



En tant qu'organisateur, 
je veux me porter volontaire pour superviser un événement, 
afin d'aider à son organisation
Critères d'acceptation :

- Je peux me porter volontaire sur n'importe quel événement validé
- Je ne peux pas me porter volontaire deux fois sur le même événement
- L'admin peut voir la liste des organisateurs volontaires par événement



En tant qu'organisateur, 
je veux accéder à la liste des participants inscrits à un événement, 
afin de savoir qui viendra le jour J.
Critères d'acceptation :

- Je vois : nom et prénom de chaque inscrit
- Je vois le nombre total d'inscrits
- Cette liste n'est visible que par les organisateurs et admins, pas par les membres



En tant qu'administrateur, 
je veux valider un événement proposé, 
afin de le publier sur le site.
Critères d'acceptation :

- Je vois la liste de tous les événements en attente
- Je peux consulter tous les détails avant de valider
- Une fois validé, l'événement apparaît immédiatement sur la page publique



En tant qu'administrateur, 
je veux refuser un événement proposé, 
afin de ne garder que ceux que j'approuve.
Critères d'acceptation :

- Je peux ajouter un motif de refus
- L'organisateur est notifié du refus avec le motif
- L'événement refusé n'apparaît pas sur le site



En tant qu'administrateur, 
je veux changer le rôle d'un utilisateur, 
afin de lui donner plus ou moins de droits.
Critères d'acceptation :

- Je peux passer un membre en organisateur ou en admin
- Je peux rétrograder un organisateur en membre
- Un admin ne peut pas modifier son propre rôle
- Le changement de rôle est immédiat