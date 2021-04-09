# Installation de rasa  

### Installation nécessaire
Installation python 3.8 et 3.6.8  
Installation de Microsoft Visual C++ > 14.O  
Installation Visual Studio build tools  
Installation openSSL  

### Check de version nécessaire
Ouverture d'un cmd:  
- Check version openSSL : openSSL version
- Check version python : py -3.6 --version (doit être python 3.6.8)

### Création de l'environnement python  
Ouverture d'un cmd visual studio builds tools : Windows > Visual studio installer > Installé > Visual Studio Builds Tools <annee> > Lancer
- Créer un répertoire pour la mise en place de l'environnement python (Document principalement)
- Aller dans le répertoire
- Lancer la commande py -3.6 -m venv ./<nom_de_l'env> ##-m permet de jouer un module en tant que script -3.6 prend la dernière version 3.6 installé
- Aller dans ./<nom_de_l'env>/Scripts 
- lancer activate.bat ( Vérification du nom de l'env dans l'invit de commande entre parenthèse avant la ligne d'invit)
- Refaire la partie #Check de version nécessaire
	
### Installation rasa v1.2.3  
<Dossier d'installation de openSSL> = installOpenSSL  
Dans cmd visual studio builds tools  
- Mettre en place les paths nécessaire
    - set INCLUDE=<installOpenSSL>\include;%INCLUDE ##Sans guillemets
    - set LIB=<installOpenSSL>\include;%LIB ##Sans guillemets
- pip install setuptools-rust
- pip install cryptography
- pip install rasa==1.2.3
- vérification de l'installation rasa : rasa --version (Vérifier qu'un rasa.exe se trouve dans le dossier)


### Erreurs possibles  
- Microsoft Visual Studio 14.0 ou supérieur est nécessaire : l'installation de Visual Studio Builds tools n'est pas fait (attention redémarrage nécessaire) ou le cmd n'est pas lancé depuis Visual studio build tools
- Tensorflow n'est pas reconnu ou n'a pas la version associé : la version de python n'est pas la bonne.
 
(Facultatif) 
### Installation par anaconda  
- Installation anaconda pour python 3.8
- Installation python 3.8 
- Installation de Microsoft Visual C++ > 14.O

### Check de version nécessaire
- Ouverture d'un cmd anaconda:
- Windows > rechercher ananconda prompt
    - Check version python : py -3.6 --version (doit être python 3.6.8)

### Creation de l'environnement anaconda
- conda create <nom_de_lenv> python=3.6
- conda activate <nom_de_lenv>
- faire les manipulations #Installation rasa 1.2.3