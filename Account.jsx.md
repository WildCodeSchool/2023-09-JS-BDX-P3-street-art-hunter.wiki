# Composant Account

Le composant `Account` sert de page pour le compte utilisateur dans l'application. Il permet aux utilisateurs de voir leurs informations, leurs captures et de gérer leur compte.

## Fonctionnalités

- **Affichage des Points** : Affiche le nombre de points de l'utilisateur avec une icône de pièce de monnaie.
- **Gestion du Compte** :
  - Permet à l'utilisateur de modifier ses informations de compte.
  - Offre une option pour se déconnecter.
  - Propose une option pour supprimer le compte.

## Structure

Le composant utilise `useLogin` pour accéder aux informations de l'utilisateur et aux fonctions de gestion du compte, et `useAdminContext` pour la suppression du compte.

### Navigation

- Utilise `useNavigate` de `react-router-dom` pour la navigation entre les pages.

### Captures d'Utilisateur

- Les captures d'utilisateur sont récupérées via `useOutletContext` et affichées à l'aide de `ItemList`.

### Slider

- Un `Slider` est utilisé pour naviguer entre les vues "Infos" et "Arts" de la page du compte.

## Comportement

- **Suppression de Compte** :
  - La fonction `handleDelete` appelle `removeUser` avec l'ID de l'utilisateur puis déclenche la déconnexion.

## Affichage

- Les informations de base de l'utilisateur (pseudo, email, code postal, ville) sont affichées en haut.
- En dessous, un slider permet de naviguer entre les informations du compte et les œuvres d'art capturées par l'utilisateur.
- Chaque capture est présentée avec son image, le titre de l'œuvre, l'auteur, ainsi que la date et l'heure de la capture.

## Code

```jsx
function Account() {
  // Hooks et état
  const { user, logout } = useLogin();
  const { removeUser } = useAdminContext();
  const navigate = useNavigate();
  const { userCaptures } = useOutletContext();

  // Gestion des actions
  const handleDelete = async () => {
    removeUser(user.id);
    logout();
  };

  // Rendu
  return (
    <div className="allow-scroll-container">
      {/* Affichage du compte et des captures */}
    </div>
  );
}
