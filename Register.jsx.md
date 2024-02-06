# Composant Register

Le composant `Register` permet aux nouveaux utilisateurs de s'inscrire dans l'application en fournissant leurs informations personnelles et d'authentification.

## Fonctionnalités

- **Formulaire d'Inscription** : Collecte des informations telles que le pseudo, l'adresse email, le code postal, la ville, et le mot de passe.
- **Validation des Entrées** : Vérifie la validité de l'adresse email et la correspondance des mots de passe.
- **Vérification de l'Unicité** : Assure que le pseudo et l'adresse email ne sont pas déjà utilisés.

## Utilisation des Hooks

- `useState` pour gérer les valeurs du formulaire et les messages d'alerte.
- `useLogin` pour accéder à la fonction `register` qui soumet les données d'inscription.

## Structure du Formulaire

Le formulaire est composé de champs pour le pseudo, l'email, le code postal, la ville, le mot de passe, et la confirmation du mot de passe. Chaque champ est surveillé pour la mise à jour de l'état du formulaire :

```jsx
<input
  type="text"
  name="username"
  id="username"
  value={formData.username}
  onChange={(e) => updateRegisterForm("username", e.target.value)}
/>
```

## Validation des Champs

La fonction `validateField` est utilisée pour vérifier chaque champ du formulaire avant la soumission :

```jsx
const validateField = (fieldName, value) => {
  // Logique de validation spécifique au champ
};
```

## Soumission du Formulaire

La fonction `handleSubmit` est déclenchée à la soumission du formulaire. Elle effectue les validations nécessaires et invoque la fonction `register` si les données sont valides :

```jsx
const handleSubmit = async (e) => {
  e.preventDefault();
  // Vérification des données du formulaire et appel à `register`
};
```

## Vérifications Asynchrones

Des vérifications asynchrones sont effectuées pour s'assurer de l'unicité du pseudo et de l'email :

```jsx
const usernameExists = await checkUsernameExists(formData.username);
const emailExists = await checkEmailExists(formData.email);
```

## Navigation

Des liens `Link` sont utilisés pour rediriger les utilisateurs vers la page de connexion ou la page de récupération du mot de passe si nécessaire.

## Affichage des Messages d'Erreur

Les messages d'erreur sont affichés sous les champs concernés si des validations échouent.