**CU1 — S'inscrire sur le site**

Portée : Site web Eventify

Niveau : Utilisateur

Acteur principal : Visiteur

Déclencheur : Le visiteur veut accéder aux fonctionnalités avancées

Garanties minimales : Le visiteur reste sur la page d'inscription

Garanties de succès : Le visiteur a un compte et est connecté

Scénario nominal :

- Le visiteur clique sur "S'inscrire"
- Le visiteur remplit le formulaire (nom, prénom, email, mot de passe)
- Le système vérifie que l'email n'est pas déjà utilisé
- Le système crée le compte avec le rôle "membre"
- Le système connecte automatiquement l'utilisateur
- Le système redirige vers la liste des événements

Extensions :

3a. L'email est déjà utilisé → message d'erreur "email déjà associé à un compte"
2a. Le mot de passe est trop court (moins de 8 caractères) → message d'erreur






**CU2 — Se connecter**

Portée : Site web Eventify

Niveau : Utilisateur

Acteur principal : Utilisateur inscrit

Déclencheur : L'utilisateur veut accéder à son compte

Garanties minimales : L'utilisateur reste sur la page de connexion

Garanties de succès : L'utilisateur est connecté et redirigé

Scénario nominal :

- L'utilisateur clique sur "Se connecter"
- L'utilisateur saisit son email et mot de passe
- Le système vérifie les identifiants
- Le système ouvre la session
- Le système redirige vers la liste des événements



Extensions :

3a. Email ou mot de passe incorrect → message d'erreur générique "identifiants incorrects"
3b. Compte inexistant → même message d'erreur (ne pas préciser lequel des deux est faux, sécurité)





**CU3 — Consulter les événements**

Portée : Site web Eventify

Niveau : Utilisateur

Acteur principal : Visiteur (connecté ou non)

Déclencheur : Le visiteur arrive sur le site

Garanties minimales : Aucune

Garanties de succès : Le visiteur voit la liste des événements validés

Scénario nominal :

- Le visiteur arrive sur la page d'accueil
- Le système affiche la liste des événements validés triés par date
- Chaque événement affiche : nom, date, lieu, prix
- Le visiteur clique sur un événement pour voir ses détails
- Le système affiche la page détaillée de l'événement



Extensions :

2a. Aucun événement à venir → message "Aucun événement prévu pour le moment"



**CU4 — S'inscrire à un événement**

Portée : Site web Eventify

Niveau : Utilisateur

Acteur principal : Utilisateur connecté

Déclencheur : L'utilisateur veut participer à un événement

Garanties minimales : L'inscription n'est pas enregistrée

Garanties de succès : L'utilisateur est inscrit à l'événement

Scénario nominal :

- L'utilisateur consulte la page d'un événement
- L'utilisateur clique sur "S'inscrire"
- Le système vérifie que l'utilisateur est connecté
- Le système vérifie que l'utilisateur n'est pas déjà inscrit
- Le système vérifie que l'événement n'est pas complet
- Le système enregistre l'inscription
- L'utilisateur voit une confirmation



Extensions :

3a. L'utilisateur n'est pas connecté → redirection vers la page de connexion
4a. L'utilisateur est déjà inscrit → message "Vous êtes déjà inscrit à cet événement"
5a. L'événement est complet → message "Cet événement est complet"



**CU5 — Proposer un événement**

Portée : Site web Eventify

Niveau : Utilisateur

Acteur principal : Organisateur

Déclencheur : L'organisateur veut créer un nouvel événement

Garanties minimales : L'événement n'est pas créé

Garanties de succès : L'événement est en attente de validation

Scénario nominal :

- L'organisateur clique sur "Créer un événement"
- L'organisateur remplit le formulaire (nom, description, lieu, date, prix, nombre max de participants)
- Le système vérifie que tous les champs obligatoires sont remplis
- Le système enregistre l'événement avec le statut "en attente"
- L'événement attend la validation d'un administrateur



Extensions :

3a. Un champ obligatoire est manquant → message d'erreur sur le champ concerné
2a. La date est dans le passé → message d'erreur "La date doit être future"



**CU6 — Valider ou refuser un événement**

Portée : Site web Eventify

Niveau : Utilisateur

Acteur principal : Administrateur

Déclencheur : Un organisateur a proposé un événement

Garanties minimales : Le statut de l'événement ne change pas

Garanties de succès : L'événement est publié ou refusé

Scénario nominal (validation) :

- L'admin consulte la liste des événements en attente
- L'admin clique sur un événement pour voir ses détails
- L'admin clique sur "Valider"
- Le système passe l'événement au statut "validé"
- L'événement apparaît sur la page publique



Extensions :

3a. L'admin clique sur "Refuser" → le système demande un motif → l'événement passe au statut "refusé" → l'organisateur est notifié



**CU7 — Gérer les rôles des utilisateurs**

Portée : Site web Eventify

Niveau : Utilisateur

Acteur principal : Administrateur

Déclencheur : L'admin veut changer le rôle d'un utilisateur

Garanties minimales : Le rôle ne change pas

Garanties de succès : Le rôle de l'utilisateur est mis à jour

Scénario nominal :

- L'admin consulte la liste des utilisateurs
- L'admin clique sur un utilisateur
- L'admin choisit le nouveau rôle (membre / organisateur / admin)
- Le système met à jour le rôle
- L'utilisateur a accès aux nouvelles fonctionnalités associées à son rôle



Extensions :

3a. L'admin tente de se rétrograder lui-même → message d'erreur "Impossible de modifier son propre rôle"



**CU8 — Supprimer son compte**

Portée : Site web Eventify

Niveau : Utilisateur

Acteur principal : Utilisateur connecté

Déclencheur : L'utilisateur veut quitter la plateforme

Garanties minimales : Le compte n'est pas supprimé

Garanties de succès : Le compte et toutes ses données sont supprimés

Scénario nominal :

- L'utilisateur va dans les paramètres de son compte
- L'utilisateur clique sur "Supprimer mon compte"
- Le système demande une confirmation
- L'utilisateur confirme
- Le système supprime le compte et toutes ses inscriptions
- Le système déconnecte l'utilisateur et le redirige vers la page d'accueil



Extensions :

4a. L'utilisateur annule → retour aux paramètres, rien ne change