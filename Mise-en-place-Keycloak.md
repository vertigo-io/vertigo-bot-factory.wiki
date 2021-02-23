### Ajout des dépendances
Dans le pom.xml parent
- Ajout de vertigo-vega :   
```
<dependency>
	<groupId>io.vertigo</groupId>
	<artifactId>vertigo-vega</artifactId>
	<version>${vertigo.version}</version>
</dependency>
```
- Ajout du connecteur vertigo : 
```
<dependency>
	<groupId>io.vertigo</groupId>
	<artifactId>vertigo-keycloak-connector</artifactId>
	<version>${vertigo.version}</version>
</dependency>
```

Dans le web.xml : 
```
<init-param>
	<param-name>delegate-authentication-handler-component</param-name>
	<param-value>loginServices</param-value>
</init-param>
```

### Mise en place du service de login
- Extends la classe AbstactKeycloakDelegateAuthenticationHandler
- Implements la classe Activeable
```
 public class LoginServices extends AbstactKeycloakDelegateAuthenticationHandler implements Component, Activeable 
```
- Injecter la liste de connecteur keycloak
```
@Inject 
private List<KeycloakDeploymentConnector> keycloakDeploymentConnectors;
```

- Ajouter la méthode doLogin qui vérifie la connexion et se connecte avec le token keycloak (la méthode loginWithPrincipal est aussi à créer)
```
	@Override
	public boolean doLogin(HttpServletRequest request, HttpServletResponse response) {
		if (!isAuthenticated()) {
			// we should have a Principal
			final KeycloakPrincipal keycloakPrincipal = (KeycloakPrincipal) request.getUserPrincipal();

                        //log with login inside the principal
			loginWithPrincipal(keycloakPrincipal);
			try {
				//redirect to home
			} catch (final IOException e) {
				throw WrappedException.wrap(e);
			}
			//consumed by redirect
			return true;
		}
		//not consumed
		return false;
	}
```
- Ajout des méthodes start et stop
```
	@Override
	public void start() {
		Assertion.check().isNotNull(keycloakDeploymentConnectors);
		//---
		final Optional<KeycloakDeploymentConnector> keycloakDeploymentConnectorOpt = keycloakDeploymentConnectors.stream().filter(connector -> "main".equals(connector.getName())).findFirst();
		init(keycloakDeploymentConnectorOpt.get());

	}

	@Override
	public void stop() {
		// TODO Auto-generated method stub
		// do nothing
	}
```

### Modification yaml
Attention à l'indentation dans le yaml. <br/>
Dans le yaml associé au projet :  
- Ajouter la dépendance à keycloak
```
io.vertigo.connectors.keycloak.KeycloakFeatures:
  features:
    - deployment:
```