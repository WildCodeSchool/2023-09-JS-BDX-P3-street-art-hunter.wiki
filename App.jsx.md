# Composant App

Le composant `App` sert de composant racine pour l'application React. Il utilise `react-router-dom` pour gérer la navigation et affiche des notifications à l'aide de `react-toastify`.

## Structure

Le composant `App` contient deux éléments principaux :

1. **`<Outlet />`** : Un composant de `react-router-dom` qui rend les composants enfants correspondant à la route actuelle.
2. **`<ToastContainer />`** : Un conteneur pour les notifications géré par `react-toastify`.

## Condition d'Affichage de la Barre de Navigation

La barre de navigation (`<Navbar />`) est conditionnellement rendue en fonction du chemin d'accès actuel. Elle n'est pas affichée sur l'écran titre (`"/"`).

```jsx
const isTitleScreen = location.pathname === "/";
{!isTitleScreen && <Navbar />}
