# Composant ResetPasswordForm

Le composant `ResetPasswordForm` permet aux utilisateurs de réinitialiser leur mot de passe en vérifiant d'abord leur nom d'utilisateur et leur adresse email, puis en soumettant un nouveau mot de passe.

## Fonctionnalités

- **Vérification de l'Utilisateur** : Demande à l'utilisateur de saisir son nom d'utilisateur et son adresse email pour vérifier son existence dans la base de données.
- **Réinitialisation du Mot de Passe** : Permet à l'utilisateur de saisir un nouveau mot de passe une fois son identité vérifiée.
- **Navigation Automatique** : Redirige l'utilisateur vers la page de connexion après la réinitialisation réussie du mot de passe.

## Utilisation des Hooks

- `useState` pour gérer les valeurs du formulaire et l'état de vérification de l'utilisateur.
- `useNavigate` pour rediriger l'utilisateur après la soumission du nouveau mot de passe.
- `useLogin` pour accéder à `apiService` et effectuer les requêtes nécessaires.

## Processus de Réinitialisation

### Étape 1 : Vérification de l'Utilisateur

L'utilisateur doit fournir son nom d'utilisateur et son adresse email. Ces informations sont envoyées à l'API pour vérification :

```jsx
<form onSubmit={handleUsernameAndEmailSubmit}>
  {/* Champs pour le nom d'utilisateur et l'email */}
  <button type="submit">Vérifier le nom d'utilisateur</button>
</form>
```

### Étape 2 : Changement du Mot de Passe

Si l'utilisateur existe, il est invité à saisir un nouveau mot de passe :

```jsx
<form onSubmit={handlePasswordChangeSubmit}>
  {/* Champ pour le nouveau mot de passe */}
  <button type="submit">Changer le mot de passe</button>
</form>
```

## Gestion des États

- `userExists` détermine l'affichage du formulaire de réinitialisation du mot de passe.
- `formValue` stocke les saisies de l'utilisateur dans les champs du formulaire.

## Soumission des Formulaires

- `handleUsernameAndEmailSubmit` gère la soumission des informations d'identité de l'utilisateur.
- `handlePasswordChangeSubmit` traite la réinitialisation du mot de passe.

## Navigation et API

Après une réinitialisation réussie, l'utilisateur est redirigé vers la page de connexion. Les interactions avec l'API sont gérées par `apiService`.

