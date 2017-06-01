# partage des fichiers
ici j'ai fait mon chois sur le service owncloud car il simple à mettre en place et la configuration se fait sur interface graphique de owncloud
dans un premier temps, la commande suivante vous permet de lancer le service
créer un répertoire chez moi c'est mkdir owncloud, en suite tapez la commande suivante   
docker run -p 80:80 -p 443:443 -d -v /owncload:/var/www/html owncloud:latest
ce qui vous permet avec l'image (owncloud:latest) de créer un conteneur donc le volume est (/owncload:/var/www/html) sur le port 80 en arrière plan
# configuration
une fois ceci fait, lancer un navigateur et connectez vous en tant qu'administrateur. Une fois connecté, cliquez sur l'onglet de votre nom d'administrateur, puits sur utilisateur ce qui vous permettra de créer les différents groupes en y associant les utilisateurs
# partages des fichiers
ceci dit il y a une icone  avec un insigne + cliquez dessus, créer un dossier, et faite un drag and drop d'un fichier vers ce dossier , survolez le fichier, il y a un onglet de parte qui arrive dessus, cliquez sur partage, saisissez le nom de celui avec le quel vous désire le partager puis cliquez sur enter, ceci dit conectez vous avec les identifiants de cette utilisateur, la vous verrez normalement le fichier partager.
