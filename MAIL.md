#  présentation de la mission 2  le MAIL

Créer un dossier par exemple mail qui contiendra toutes les fichiers de config mail, puis créez dans ce dossier 4 nouveaux fichiers : "Docker file" et "start.sh","server.key" et "server.crt" **OU** pour les deux derniers fichiers, on génère nous même notre certificat tls. en suite  Créer 2 dossiers : "postfix" et "dovecot". Dans le dossier postfix, creer 3 fichiers : "aliases", "main.cf" et "master.cf". Dans le dossier dovecot, creer 6 fichier dont: "dovecot.conf", "10-auth.conf", "10-mail.conf","10-master.conf","10-ssl.conf" et "20-pop3.conf". Copier-coller s'y le contenu de ses fichiers se trouvant ici https://github.com/mix92/HELLO/tree/master/Mail.

il nous suffit maintenant dans le Shell, de faire la commande suivante pour créer l'image
 docker build -t wt13/mail .

et ensuite construire le conteneur grâce à la commande:
 docker run -d -p 25:25 -p 993:993 -p 995:995  wt13/mail

Le conteneur mail est maintenant lancé et vous pouvez à présent envoyer et recevoir des mails.

mais après plusieurs teste d'envoie pas de succès par conséquent le service mail n'est pas toujours fonctionnel   