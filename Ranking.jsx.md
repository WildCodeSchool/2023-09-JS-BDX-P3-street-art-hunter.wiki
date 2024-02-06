# Composant Ranking

Le composant `Ranking` affiche un classement des utilisateurs en fonction de leurs points. Il utilise le contexte `LoginContext` pour accéder au service API et récupérer les données de classement.

## Fonctionnalités

- **Affichage du Classement** : Liste les utilisateurs et leurs points, montrant leur position dans le classement.
- **Récupération des Données** : Utilise une fonction asynchrone `getRanking` pour récupérer les données de classement depuis l'API.

## Utilisation des Hooks

- `useState` pour stocker le classement des utilisateurs (`usersRank`).
- `useEffect` pour exécuter `getRanking` au montage du composant et récupérer les données.
- `useLogin` pour accéder à `apiService` et effectuer la requête API.

## Requête API

La fonction `getRanking` effectue une requête GET pour récupérer le classement des utilisateurs :

```jsx
const getRanking = async () => {
  try {
    const response = await apiService.get(`${import.meta.env.VITE_BACKEND_URL}/api/ranks/`);
    setUsersRank(response.data[0]);
  } catch (error) {
    console.error("Error getting ranking");
  }
};
```

Cette fonction est appelée une fois au montage du composant grâce à useEffect.

## Affichage du Classement

Le classement est affiché sous forme de liste, chaque utilisateur étant représenté par son pseudo et le nombre de points accumulés :

```jsx
{usersRank.map((rank) => (
  <p className="mb-30 mr-30" key={rank.id}>
    <img src={miniCoin} alt="coin" /> x {rank.points} - {rank.username}
  </p>
))}
```

## Styles et CSS

- `.allow-scroll-container` et `.allow-scroll` assurent un défilement si le contenu dépasse la taille de l'écran.
- `.ranking-page` est stylisé pour centrer le contenu et gérer l'overflow.