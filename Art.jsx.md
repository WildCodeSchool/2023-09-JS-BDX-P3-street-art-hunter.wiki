# Composant Art

Le composant `Art` affiche une galerie d'œuvres d'art associées à un artiste spécifique. Il utilise l'identifiant de l'artiste (`artistId`) pour récupérer et présenter les œuvres d'art correspondantes.

## Fonctionnalités

- Affichage du nom de l'artiste et de sa galerie d'œuvres.
- Utilisation de `ModalImage` pour afficher une version agrandie de chaque œuvre d'art au clic.
- Récupération des données des œuvres d'art et des informations de l'artiste depuis une API.

## Dépendances

- `react-modal-image` : Permet l'affichage des images dans une fenêtre modale.
- `useParams` de `react-router-dom` : Extrait l'`artistId` de l'URL.

## État et Effets

- `arts` : Un tableau contenant les œuvres d'art à afficher.
- `artistName` : Le nom de l'artiste récupéré depuis l'API.
- `useEffect` : Charge les données de l'artiste et ses œuvres d'art au montage du composant, en utilisant `artistId`.

## Appels API

Deux appels API sont effectués :
1. Pour récupérer les informations de l'artiste, y compris son nom.
2. Pour récupérer les œuvres d'art associées à cet artiste.

```jsx
useEffect(() => {
  // Récupération des informations de l'artiste
  // Récupération des œuvres d'art de l'artiste
}, [artistId]);
```

## Rendu

- Affiche le nom de l'artiste au-dessus de la galerie.
- Itère sur le tableau arts pour afficher chaque œuvre d'art en utilisant `ItemList` et `ModalImage`.

```jsx
return (
  <div className="allow-scroll-container">
    <h1>Galerie - {artistName}</h1>
    {/* Boucle sur les œuvres d'art pour leur affichage */}
  </div>
);
```

## Styles et CSS

- `.allow-scroll-container` : Assure que le conteneur permet le défilement si le contenu dépasse la hauteur de la fenêtre.
- `.list-container` : Style appliqué à la liste des œuvres pour gérer leur présentation.