# Composant UpdateUser

Le composant `UpdateUser` permet aux utilisateurs de mettre à jour leurs informations personnelles, telles que le pseudo, l'adresse email, le code postal, la ville, et le mot de passe.

## Fonctionnalités

- **Modification des Informations Utilisateur** : Offre un formulaire pour modifier les informations de l'utilisateur actuellement connecté.
- **Validation des Champs** : Vérifie la validité des entrées de l'utilisateur avant la soumission du formulaire.
- **Mise à Jour et Déconnexion** : Met à jour les informations de l'utilisateur dans la base de données et déconnecte l'utilisateur.

## Utilisation des Hooks

- `useState` pour stocker et mettre à jour les valeurs du formulaire et les messages d'alerte.
- `useLogin` pour accéder à la fonction `logout` et aux informations de l'utilisateur.
- `useAdminContext` pour accéder à la fonction `updateUser` qui envoie les données mises à jour.

## Structure du Formulaire

Le formulaire comprend plusieurs champs d'entrée correspondant aux informations de l'utilisateur, ainsi que des boutons pour soumettre le formulaire ou annuler les modifications :

```jsx
<form onSubmit={handleSubmit}>
  <input type="text" name="username" /* autres attributs */ />
  <input type="text" name="email" /* autres attributs */ />
  <input type="text" name="postcode" /* autres attributs */ />
  <input type="text" name="city" /* autres attributs */ />
  <input type="password" name="password" /* autres attributs */ />
  <input type="password" name="confirmation" /* autres attributs */ />
</form>
```

## Validation des Champs

Les champs sont validés à l'aide de la fonction `validateField` qui vérifie chaque champ en fonction de critères spécifiques (par exemple, la validité de l'adresse email ou la correspondance des mots de passe).

## Soumission du Formulaire

La fonction `handleSubmit` gère la soumission du formulaire. Elle vérifie d'abord la validité des champs, affiche des messages d'alerte si nécessaire, et envoie les données mises à jour via la fonction `updateUser`. Enfin, elle déconnecte l'utilisateur pour que les modifications prennent effet.

## Navigation

Utilise `useNavigate` pour rediriger l'utilisateur après la mise à jour réussie de ses informations.

## Messages d'Alerte

Des messages d'alerte sont affichés sous les champs correspondants pour informer l'utilisateur des erreurs de validation.