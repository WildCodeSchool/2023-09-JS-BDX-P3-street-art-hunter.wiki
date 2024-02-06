# Configuration des Routes

Le fichier de configuration des routes est une partie centrale de notre application React. Il définit la structure de navigation de notre application en utilisant `react-router-dom`. Cette page décrit la structure et les composants utilisés dans notre configuration de routage.

## Aperçu

Notre application utilise `createBrowserRouter` pour définir une collection d'objets de route. Chaque route est associée à un composant qui est rendu lorsque l'URL correspond au chemin de la route.

## Définitions des Routes

Voici une explication de chaque route et son rôle au sein de l'application :

- `/` (Accueil)
  - **Loader** : `rootAppLoader` prépare les données initiales de l'application.
  - **Élément** : Le composant `App` sert de conteneur principal pour l'application.
  - **Enfants** :
    - `/map` affiche la carte et la localisation de l'utilisateur.
    - `/galerie/arts` et `/galerie/artistes` affichent respectivement les galeries d'œuvres d'art et d'artistes.

- `/mon-compte` (Compte)
  - **Élément** : `LogoutUser` est affiché si l'utilisateur n'est pas authentifié.
  - **Loader** : `accountLoader` récupère les données du compte utilisateur.
  - **Enfants** :
    - `/mon-compte/informations` affiche les informations du compte utilisateur.
    - `/mon-compte/arts` affiche les œuvres soumises par l'utilisateur.
    - `/mon-compte/modifier` permet à l'utilisateur de mettre à jour ses informations de compte.

- `/connexion` (Connexion)
  - **Élément** : `Login` fournit un formulaire de connexion pour l'authentification des utilisateurs.

- `/inscription` (Inscription)
  - **Élément** : `Register` fournit un formulaire d'inscription pour les nouveaux utilisateurs.

- `/classement` (Classement)
  - **Élément** : `Ranking` affiche le classement des utilisateurs.

- `/administration` (Administration)
  - **Élément** : `AdminUser` est rendu pour les tâches administratives.
  - **Enfants** :
    - `/administration` charge les images en attente de validation.
    - `/administration/modifier-artistes/:artistId` permet la modification des détails de l'artiste.
    - `/administration/modifier/:id` permet la modification des détails d'une œuvre d'art de rue spécifique.

- `/changer-mot-de-passe` (Réinitialisation du Mot de Passe)
  - **Élément** : `ResetPasswordForm` permet aux utilisateurs de réinitialiser leur mot de passe.

## Fournisseurs de Contexte

Notre configuration de routage enveloppe également certaines routes avec des fournisseurs de contexte pour transmettre l'état global :

- `LoginProvider` fournit l'état et les fonctionnalités d'authentification.
- `AdminContextProvider` fournit l'état et les fonctions liées aux tâches administratives.
- `CaptureContextProvider` gère l'état lié aux captures des utilisateurs.

## Composants Supplémentaires

- `AdminUser`, `LoggedUser` et `LogoutUser` sont des composants utilisés pour contrôler le rendu des routes en fonction du statut d'authentification de l'utilisateur.

## Chargeurs de Route

Certaines routes ont des chargeurs associés :

- `rootAppLoader` récupère les données initiales nécessaires au bon fonctionnement de l'application.
- `accountLoader` récupère les détails du compte de l'utilisateur connecté.
- `getLocalisation` récupère les données de localisation actuelles pour la carte.
- `getStreetArtByIdLoader` récupère les détails d'une pièce d'art de rue spécifique par son identifiant.
