# Routes Configuration

The `routes` configuration file is a central part of our React application. It defines the navigational structure of our app using `react-router-dom`. This page outlines the structure and the components used in our routing configuration.

## Overview

Our application uses a `createBrowserRouter` to define a collection of route objects. Each route is associated with a component that gets rendered when the URL matches the route's path.

## Route Definitions

Here is an explanation of each route and its purpose within the application:

- `/` (Home)
  - **Loader**: `rootAppLoader` prepares the initial app data.
  - **Element**: The `App` component serves as the main layout wrapper for the application.
  - **Children**:
    - `/map` displays the map and user's location.
    - `/galerie/arts` and `/galerie/artistes` display galleries for arts and artists, respectively.

- `/mon-compte` (Account)
  - **Element**: `LogoutUser` is shown if the user is not authenticated.
  - **Loader**: `accountLoader` fetches the user account data.
  - **Children**:
    - `/mon-compte/informations` displays user account information.
    - `/mon-compte/arts` displays user-submitted arts.
    - `/mon-compte/modifier` allows the user to update their account information.

- `/connexion` (Login)
  - **Element**: `Login` provides a login form for user authentication.

- `/inscription` (Register)
  - **Element**: `Register` provides a registration form for new users.

- `/classement` (Ranking)
  - **Element**: `Ranking` displays the leaderboard.

- `/administration` (Administration)
  - **Element**: `AdminUser` is rendered for administrative tasks.
  - **Children**:
    - `/administration` loads pending images for validation.
    - `/administration/modifier-artistes/:artistId` allows modification of artist details.
    - `/administration/modifier/:id` allows modification of specific street art details.

- `/changer-mot-de-passe` (Reset Password)
  - **Element**: `ResetPasswordForm` allows users to reset their password.

## Context Providers

Our routing configuration also wraps certain routes with context providers to pass down the global state:

- `LoginProvider` provides authentication state and functionality.
- `AdminContextProvider` provides state and functions related to admin tasks.
- `CaptureContextProvider` manages state related to user captures.

## Additional Components

- `AdminUser`, `LoggedUser`, and `LogoutUser` are components used to control the rendering of routes based on user authentication status.

## Route Loaders

Some routes have loaders associated with them:

- `rootAppLoader` fetches initial data needed for the app to function properly.
- `accountLoader` fetches the logged-in user's account details.
- `getLocalisation` fetches the current location data for the map.
- `getStreetArtByIdLoader` fetches details of a specific street art piece by ID.
