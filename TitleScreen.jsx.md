# Composant TitleScreen

Le composant `TitleScreen` sert d'écran de titre pour l'application. Il offre aux utilisateurs les options de connexion, d'inscription ou de continuation en tant que visiteur.

## Fonctionnalités

- **Affichage Dynamique** : Montre initialement un bouton de démarrage qui, une fois cliqué, révèle les options pour l'utilisateur.
- **Navigation** : Redirige l'utilisateur vers différentes routes (`/connexion`, `/inscription`, `/map`) en fonction de son choix.
- **Accès Direct** : Si un token est détecté dans le localStorage, redirige automatiquement vers la carte.

## Utilisation des Hooks

- `useState` pour gérer l'affichage des options de navigation.
- `useEffect` pour vérifier la présence d'un token d'authentification et rediriger si nécessaire.
- `useNavigate` de `react-router-dom` pour la gestion de la navigation.

## Processus de Navigation

### Bouton de Démarrage

Un clic sur le bouton de démarrage change l'état `showOptions` pour afficher les options de navigation :

```jsx
<button onClick={handleStartClick} type="button">
  START
</button>
```

## Options de Navigation

Une fois que `showOptions` est à `true`, l'utilisateur peut choisir de se connecter, de s'inscrire, ou de continuer en tant que visiteur :

```jsx
<button type="button" onClick={goToLogin}>SE CONNECTER</button>
<button type="button" onClick={goToSignup}>S'INSCRIRE</button>
<button type="button" onClick={continueAsGuest}>CONTINUER EN TANT QUE VISITEUR</button>
```

## Gestion de l'Événement KeyPress

La fonction `handleKeyPress` permet de naviguer en utilisant la touche "Enter" :

```jsx
const handleKeyPress = (callback) => (event) => {
  if (event.key === "Enter") {
    callback();
  }
};
```

## Redirection Automatique

Si un utilisateur est déjà connecté (token présent dans `localStorage`), il est redirigé automatiquement vers la carte :

```jsx
useEffect(() => {
  if (localStorage.getItem("token")) {
    navigate("/map");
  }
}, [navigate]);
```

## Styles et Animation

- Utilise des styles CSS pour l'animation clignotante du texte et la mise en page de l'écran de titre.
- Intègre des éléments graphiques tels que des nuages, des collines, et des buissons pour enrichir l'interface utilisateur.