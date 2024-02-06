# Composant Home

Le composant `Home` sert de page principale et affiche une carte Google Maps avec des marqueurs personnalisés pour les œuvres d'art de rue et un cercle indiquant la localisation de l'utilisateur. Il intègre également un système de capture d'image pour les utilisateurs connectés.

## Fonctionnalités

- **Affichage de la Carte** : Utilise `GoogleMap` de `@react-google-maps/api` pour afficher la carte.
- **Marqueurs Personnalisés** : Affiche des marqueurs pour chaque œuvre d'art de rue à l'aide du composant `CustomMarker`.
- **Localisation de l'Utilisateur** : Indique la position actuelle de l'utilisateur avec `CustomCircle`.
- **Système de Capture** : Permet aux utilisateurs connectés de capturer des œuvres d'art de rue à travers un processus en plusieurs étapes.

## Utilisation des Hooks

- `useState` et `useEffect` pour gérer l'état local et les effets de bord.
- `useLoadScript` pour charger le script de Google Maps API.
- `useParams` pour récupérer l'identifiant de l'artiste à partir de l'URL.
- `useCapture` et `useLogin` pour accéder aux contextes de capture et d'authentification.

## Processus de Capture

Le processus de capture est divisé en trois étapes, gérées par les composants `Step1`, `Step2`, et `Step3`, permettant respectivement de sélectionner une œuvre d'art, d'ouvrir la caméra, et de remplir un formulaire de capture.

## Géolocalisation

La localisation de l'utilisateur est obtenue et mise à jour en temps réel grâce à l'API de géolocalisation du navigateur.

## Styles et Interactions

- Le style du conteneur de la carte et des boutons est défini pour s'adapter à la taille de l'écran.
- Un effet de flash simulé est déclenché lors de la capture d'une image.
- Des boutons permettent de naviguer à travers les différentes étapes du processus de capture ou de fermer la fenêtre de capture.

## Exemple de Code

```jsx
<GoogleMap
  mapContainerStyle={containerStyle}
  center={center}
  options={{ ...mapOptions(), zoom: zoomLevel }}
  onLoad={(loadMap) => setMap(loadMap)}
  onZoomChanged={handleZoomChange}
>
  {/* Marqueurs pour les œuvres d'art */}
</GoogleMap>
```

```jsx
{isConnected && (
  <div className="camera-button-container">
    {/* Bouton pour démarrer le processus de capture */}
  </div>
)}
```

## Gestion des États de Capture

Les états de capture (`step`, `userLocation`, etc.) sont gérés via le contexte `useCapture`, permettant une intégration fluide avec les fonctionnalités de capture et de localisation.