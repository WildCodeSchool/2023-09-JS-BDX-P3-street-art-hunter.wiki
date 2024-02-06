# Composant Administration

Le composant `Administration` fournit une interface pour la gestion des validations, des utilisateurs, des œuvres d'art de rue (Street-Arts) et des artistes dans l'application. Il utilise un système de boutons interactifs pour naviguer entre ces différentes sections.

## Fonctionnalités Principales

- **Boutons d'Onglets** : Permettent de basculer entre les différentes sections de l'administration (Validations, Utilisateurs, Street-Arts, Artistes).
- **Validations** : Affiche les œuvres en attente de validation, permet leur acceptation ou leur rejet.
- **Gestion des Utilisateurs** : Liste les utilisateurs et offre une option pour les exclure.
- **Gestion des Street-Arts** : Affiche les œuvres d'art de rue et permet leur modification ou suppression.
- **Gestion des Artistes** : Liste les artistes et permet leur modification ou suppression.

## Structure

Le composant utilise les hooks suivants pour sa fonctionnalité :
- `useNavigate` pour la navigation.
- `useLoaderData` pour charger les données initiales nécessaires.
- `useLogin` et `useAdminContext` pour accéder aux fonctions d'administration.

### Boutons d'Onglets

Chaque bouton est associé à une section spécifique de l'administration et contient une image indicative qui change lors de la sélection :

```jsx
const buttons = [
  { id: 1, image: block, activeImage: questionBlock, name: "Validations" },
  { id: 2, image: block, activeImage: questionBlock, name: "Utilisateurs" },
  { id: 3, image: block, activeImage: questionBlock, name: "Street-Arts" },
  { id: 4, image: block, activeImage: questionBlock, name: "Artistes" },
];
```

## Fonction de Formatage de Date

 ```jsx
const formattedDate = (date) => {
  // Fonction pour formater une date au format JJ/MM/AAAA
};
```

## Gestion des Options

Un clic sur un bouton d'option met à jour l'onglet actif et modifie l'affichage en conséquence :

```jsx
const handleOptionClick = (id) => {
  setActiveButton(id);
};
```

## Validation des Images en Attente

Permet de changer le statut d'une image en attente et de mettre à jour l'affichage :

```jsx
const changePendingImage = async (id, status, userId) => {
  // Appel API pour changer le statut et mise à jour de l'affichage
};
```

## Composants Utilisés

- `InfiniteScrollComponent` : Utilisé pour charger dynamiquement le contenu des sections Utilisateurs, Street-Arts et Artistes.

## Exemple d'Utilisation des Boutons d'Onglets

```jsx
<div className="admin-buttons mt-40 mb-30">
  {buttons.map((button) => (
    <button
      key={button.id}
      type="button"
      onClick={() => handleOptionClick(button.id)}
      className="block-button"
    >
      <div className="button-name">{button.name}</div>
      <img
        src={activeButton === button.id ? button.activeImage : button.image}
        alt={`Button ${button.id}`}
      />
    </button>
  ))}
</div>
```

## Affichage Conditionnel

Le composant gère l'affichage conditionnel basé sur l'onglet actif pour afficher le contenu correspondant à la section sélectionnée.

```jsx
{activeButton === buttons.find((button) => button.name === "Validations").id && (
  <div>{/* Contenu des validations */}</div>
)}
```
