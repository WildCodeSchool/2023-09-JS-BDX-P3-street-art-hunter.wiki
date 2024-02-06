# Composant Login

Le composant `Login` fournit une interface de connexion pour les utilisateurs. Il permet aux utilisateurs d'entrer leur pseudo et mot de passe pour s'authentifier dans l'application.

## Fonctionnalités

- **Formulaire de Connexion** : Permet à l'utilisateur de saisir son pseudo et son mot de passe.
- **Authentification** : Utilise la fonction `login` du contexte `useLogin` pour authentifier l'utilisateur.
- **Navigation** : Offre des liens vers la page d'inscription et la fonctionnalité de récupération du mot de passe.

## Utilisation des Hooks

- `useState` pour gérer les valeurs du formulaire de connexion.
- `useLogin` pour accéder à la fonction `login` qui gère l'authentification.

## Gestion des Entrées du Formulaire

Les entrées du formulaire sont gérées à l'aide de l'état local `formValue`, qui stocke les valeurs de `username` et `password`. La fonction `onChange` met à jour cet état à chaque saisie de l'utilisateur.

## Structure du Formulaire

Le formulaire est composé de deux champs d'entrée pour le pseudo et le mot de passe, et d'un bouton pour soumettre le formulaire :

```jsx
<form className="mb-20">
  <label htmlFor="username" className="mb-10">Pseudo :</label>
  <input
    value={formValue.username}
    name="username"
    onChange={onChange}
    type="text"
  />

  <label htmlFor="password" className="mb-10">Mot de passe :</label>
  <input
    value={formValue.password}
    name="password"
    onChange={onChange}
    type="password"
    autoComplete="on"
  />
</form>
<button className="button" onClick={() => login(formValue)}>Valider</button>
```

# Liens de Navigation

Des liens permettent à l'utilisateur de naviguer vers la page d'inscription ou de récupération du mot de passe si nécessaire :

```jsx
<Link to="/inscription">Inscrivez vous !</Link>
<Link to="/changer-mot-de-passe">Mot de passe oublié ?</Link>
```

Styles et CSS

- `.container` et `.allow-scroll` sont utilisés pour le positionnement et le défilement du formulaire.
- `.input` pour styliser les champs d'entrée.
- `.button` pour le style du bouton de soumission.


