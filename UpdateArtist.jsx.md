# Composant UpdateArtist

Le composant `UpdateArtist` permet de modifier les informations d'un artiste spécifique dans l'application. Il utilise l'ID de l'artiste extrait de l'URL pour récupérer et afficher les données existantes, permettant ainsi à l'utilisateur de les mettre à jour.

## Fonctionnalités

- **Récupération des Données de l'Artiste** : Charge les informations actuelles de l'artiste à partir de l'API au chargement du composant.
- **Formulaire de Modification** : Permet de modifier le nom, la biographie, et le site web de l'artiste.
- **Validation des Entrées** : Vérifie que les champs du formulaire sont correctement remplis avant la soumission.
- **Soumission des Modifications** : Envoie les nouvelles données à l'API pour mise à jour et redirige vers la page d'administration.

## Utilisation des Hooks

- `useState` pour gérer l'état local du formulaire et des messages d'alerte.
- `useEffect` pour charger les informations de l'artiste au montage du composant.
- `useParams` et `useNavigate` de `react-router-dom` pour la récupération de l'ID de l'artiste et la navigation.
- `useLogin` et `useAdminContext` pour accéder aux services d'API et à la fonction de mise à jour de l'artiste.

## Structure du Formulaire

Le formulaire comprend des champs pour le nom, la biographie et le site web de l'artiste, avec une validation spécifique pour chaque champ :

```jsx
<form onSubmit={handleSubmit}>
  {/* Champs du formulaire pour nom, biographie, et site web */}
</form>
```

## Validation et Soumission

- La fonction `validateField` vérifie chaque champ avant la soumission.
- Les erreurs de validation sont stockées dans `alertMessage` et affichées sous chaque champ.
- `handleSubmit` gère la soumission du formulaire, effectue une dernière vérification de validité, puis appelle `updateArtist` avec les données mises à jour.

## Redirection

Après une mise à jour réussie, l'utilisateur est redirigé vers la page d'administration pour voir les changements appliqués ou continuer la gestion des artistes.