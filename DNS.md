# description
Le service DNS (Domain Name Service) est un service TCP/IP permettant la la traduction des adresse IP en nom de domaine. Ainsi avec l'IP 79.137.38.240, on aura par exemple le nom WWW.WT13.ephec-ti.be
# les fichiers de configurations 

une fois connecte sur votre espace de travail, créer un répertoire
mkdir /bind/bind/etc
dans ce répertoire, mettez les différents fichiers de config se trouvant ici
https://github.com/mix92/HELLO/tree/master/DOSDNS
il s'agit du fichier de zone, db.wt13.ephec-ti.be
les fichiers de config de bind named.conf, named.conf.local, et named.conf.option

# Installation:
la commande suivante vous permet de lancer le conteneur donc le nom est bind2 sous une image resystit/bind9:latest sur le port 53 tournant aussi bien sur UDP que TCP et donc utilisant un système de volume
docker run --name bind2 -p 53:53 -p 53:53/udp --volume=/bind/bind/etc/:/etc/bind/ resystit/bind9:latest
une fois ceci fait, avec la commande  named-checkzone wt13.ephec-ti.be. db.wt13.ephec-ti.be
vérifier si le fichier de zone est OK ceci dit, vous avez normalement un DNS fonctionnelle