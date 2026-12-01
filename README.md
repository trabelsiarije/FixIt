# FixIt — Prototype frontend

Prototype frontend interactif en français pour le projet universitaire FixIt, une application qui met en relation les habitants et les artisans locaux.

## Lancer le projet

Aucun framework, installation ou serveur n'est nécessaire.

1. Décompressez le dossier `FixIt`.
2. Ouvrez `index.html` dans Chrome, Edge ou Firefox.
3. Le prototype est prêt à être utilisé.

Une connexion Internet est nécessaire pour charger les polices et les photos distantes. Le reste de l'application fonctionne localement.

## Comptes de démonstration

Vous pouvez créer un compte depuis « Créer un compte ». Les données sont conservées dans le stockage local du navigateur.

Pour tester rapidement les deux espaces :

- **Habitant** : téléphone `11111111`, mot de passe `demo`
- **Artisan** : téléphone `22222222`, mot de passe `demo`

Les mots de passe de démonstration sont fictifs : il ne s'agit pas d'une authentification sécurisée.

## Fonctionnalités simulées

- Inscription avec choix du rôle Habitant / Artisan.
- Connexion et déconnexion de démonstration.
- Recherche d'artisans, filtres par métier et quartier, tri et disponibilité.
- Profils artisans, réalisations et avis.
- Demande de devis avec description, adresse et urgence.
- Réponse artisan avec prix et créneau.
- Acceptation, refus et annulation des demandes.
- Agenda artisan et disponibilités.
- Évaluation d'une intervention terminée.
- Modification du profil.
- Sauvegarde locale des données via `localStorage`.

## Limites du prototype

Ce projet est volontairement frontend-only : aucune API, base de données, authentification réelle, notification push, messagerie ou synchronisation entre appareils n'est configurée. Les changements sont enregistrés dans le navigateur utilisé pour la démonstration.

## Structure

```text
FixIt/
├── index.html
├── styles.css
├── app.js
└── README.md
```
