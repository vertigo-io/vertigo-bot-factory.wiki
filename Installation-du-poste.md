# Installation du poste :

### Prérequis
Installation d'éclipse (pas de version particulière)
Installation de apache tomcat 9 
Installation de Java 11

### Définition
<env_python> : dossier ou l'environnement python (étape mise en place de l'environnement rasa) a été créé.

### Récupération du code source du projet
- Demander les droits d'accès au repo git
- Cloner les sources : git clone https://github.com/vertigo-io/vertigo-bot-factory.git
- Dans Eclipse, importer un nouveau projet Maven
- Si nécessaire, changer le build path pour utiliser Java 11

### Mise en place de l'environnement rasa
Voir [Installation de rasa](https://github.com/vertigo-io/vertigo-bot-factory/wiki/Installation-rasa)


### Mise en place du contexte et tomcat
Dans le contexte.xml de vertigo-bot-executor : 
- Créer un dossier bot dans <env_python>\\\\rasa
- Remplacement de la valeur de la variable rasa_exe_path : <env_python>\\\\Scripts\\\\rasa
- Remplacement de la valeur de la variable rasa_exe_bot : <env_python>\\\\rasa\\\\bot\\\\
- Ajout un serveur tomcat 9
- Ajouter vertigo-bot-designer et vertigo-bot-executor au serveur

### Configuration d'éclipse
Le fichier formatter se trouve dans le dossier dev du repo git
- Changer le formatter : Window > Preferences > Java > Formatter > Import > formatter-eclipse

### Docker
Voir [Installation de docker](https://github.com/vertigo-io/vertigo-bot-factory/wiki/Installation-de-docker)



