# introduction
ici nous allons installer et configurer le service web. Moi j'ai choisie apache pour sa simplicité et sa robustesse
il permet ici grâce aux différents noms inscrit dans le domaine de pouvoir a travers un navigateur contacter les différents sites développés. les sites à notre disposition sont:  

Un site d'accueil présentant l'entreprise a l'adresse www.wt13.ephec-ti.be.
Un b2b pour la consultation et la vente des produits. Ce site a accès à une base de donnée MySQL b2b.wt13.ephec-ti.be.
Un intranet qui n'est donc accessible qu'aux employés de l'entreprise intranet.wt13.epehc-ti.be.
# configuration
ici j'ai choisi d'utiliser non seulement Docker file mais aussi du virtual Hosting car cela me facilitait un peut la vie
Ce docker file crée un container apache et inclue également le support de PHP5, du SSL et php5-mysql au niveau des fichiers de configurations. Pour s'y faire créer un répertoire par exemple web (mkdir web)
dirigez vous vers ce répertoire et copier s'y les fichiers de configurations se trouvant ici
https://github.com/mix92/HELLO/tree/master/web
il s'agit des trois pages web, du Docker file, et du fichier httpd.conf

# Explication du fichier apache.conf:

VirtualHost *:80 signifie que cette configuration est à considérer via le port public par défaut :80.
ServerAdmin reprend l'adresse mail de contact de l'administrateur ayant à charge ce site.
ServerName indique l'url devant être saisie par l'utilisateur pour afficher le contenu qui s'y rapporte.
ServerAlias est optionnel, il permet d'indiquer une seconde possibilité d'url permettant d'afficher le même contenu.
DocumentRoot indique le chemin que doit suivre Apache pour afficher le contenu désiré.

# instalation
une fois ceci fait, avec la commande (docker build -t apache .), construisez l'image sur lequel sera installer le conteneur apache. une fois la construction terminée, avec la commande (docker run  --name=apache -d -p 80:80 apache) lancer le conteur apache et vérifiez avec la commande (docker ps -a) s'il et UP; si c'est pas le cas regardez vos log et vérifiez vos fichiers de config
ceci étant vous avez normalement les trois site web fonctionnelle et, pour vérifier cela, il suffit d'ouvrir un navigateur et de saisir l'adresse des trois site; cela devrait normalement vous afficher les pages configurer
si c'est pas le cas versifiez vos logs et regardez aussi si le DNS est toujours fonctionnelle


 