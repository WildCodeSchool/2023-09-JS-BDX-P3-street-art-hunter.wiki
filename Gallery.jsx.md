# Composant Gallery

Le composant `Gallery` affiche une galerie d'œuvres d'art de rue (`streetArt`) et une liste d'artistes (`artists`). Il permet aux utilisateurs de naviguer entre ces deux vues grâce à un composant `Slider`.

## Fonctionnalités

- **Slider** : Permet de basculer entre la vue des œuvres d'art et celle des artistes.
- **ModalImage** : Utilisé pour afficher une version agrandie des images des œuvres d'art.
- **Navigation Dynamique** : Permet de naviguer vers des pages spécifiques en cliquant sur des boutons ou des liens.

## Structure

Le composant utilise le contexte `useAdminContext` pour accéder aux données des œuvres d'art et des artistes, et `useNavigate` de `react-router-dom` pour la navigation.

### Slider

Le `Slider` est configuré avec deux onglets :
- **Arts** : Affiche les œuvres d'art de rue.
- **Artistes** : Liste les artistes.

### Affichage des Œuvres d'Art

Chaque œuvre d'art est affichée avec :
- Une image cliquable qui ouvre une modal avec l'image en grand format.
- Le titre de l'œuvre.
- Le nom de l'artiste.
- Un lien pour s'y rendre via Google Maps.

### Liste des Artistes

Pour chaque artiste, le composant affiche :
- Le nom de l'artiste.
- Un lien vers le site web de l'artiste.
- Un bouton pour accéder à la galerie spécifique de l'artiste.

## Exemple de Rendu

```jsx
<div className="allow-scroll-container">
  <h1>Galerie</h1>
  <Slider
    leftValue="Arts"
    rightValue="Artistes"
    linkOne="/galerie/arts"
    linkTwo="/galerie/artistes"
  >
    {/* Contenu pour les œuvres d'art et les artistes */}
  </Slider>
</div>
```

## Styles et CSS

- `.allow-scroll-container` et `.allow-scroll` : Assurent que le contenu peut défiler si nécessaire.
- `.list-container` : Utilisé pour contenir et formater la liste des œuvres d'art ou des artistes.
