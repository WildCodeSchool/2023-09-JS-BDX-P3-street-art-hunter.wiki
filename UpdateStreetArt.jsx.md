# Composant UpdateStreetArt

Le composant `UpdateStreetArt` sert de page d'administration pour la mise à jour des informations relatives aux œuvres d'art de rue. Il intègre deux sous-composants principaux : `DisplayStreetArt` pour afficher les œuvres d'art et `ChangeStreetArt` pour les modifier.

## Fonctionnalités

- **Affichage des Œuvres d'Art** : Utilise le composant `DisplayStreetArt` pour lister les œuvres d'art existantes dans l'application.
- **Modification des Œuvres d'Art** : Permet la mise à jour des informations des œuvres d'art via le composant `ChangeStreetArt`.

## Structure

La page est divisée en deux sections principales :
- Une section pour l'affichage des œuvres d'art (`DisplayStreetArt`).
- Une autre section dédiée à la modification des informations (`ChangeStreetArt`).

```jsx
<div className="admin-split">
  <div className="admin-split-child">
    <DisplayStreetArt />
  </div>
  <div className="mt-20 ml-20 admin-split-child">
    <ChangeStreetArt />
  </div>
</div>
```

## Styles et Mise en Page

- La classe `.admin-page` est utilisée pour styliser la page principale d'administration.
- `.allow-scroll-container` assure que le contenu peut défiler verticalement si nécessaire.
- `.admin-buttons` peut contenir des boutons ou des options supplémentaires pour la gestion des œuvres d'art.
- `.admin-split` divise l'espace visuel pour séparer clairement les zones d'affichage et de modification.
- Les classes `.mt-20` et `.ml-20` ajoutent des marges pour espacer esthétiquement les composants.

## Interaction Utilisateur

Les administrateurs peuvent naviguer entre les œuvres d'art affichées et sélectionner celles qu'ils souhaitent modifier. Le processus de mise à jour se fait à travers une interface utilisateur intuitive fournie par `ChangeStreetArt`.