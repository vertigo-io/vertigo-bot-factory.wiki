### Prérequis 
- Lancer les containeurs docker

### Paramétrage
- Se connecter au keycloak en admin : localhost:8200/auth
  - admin
  - changeme
- Ajouter un realm
- Ajouter un client : clients > create
- Aller dans l'onglet installation du client
  - Sélectionner le format Keycloak OIDC JSON
  - Récupérer le fichier pour la mise en place dans le projet
- Ajouter un utilisateur:
  - Aller dans Manage > Users > Add Users
  - Mettre un mot de passe : > Credentials