# introduction
dans le cadre de notre projet, l'entreprise doit disposer d'un système de voip, il s'agit d'un système de téléphonie sur IP pour permettre aux différents employer de l'entreprise de pouvoir se joindre entre eux aussi bien à l'intérieur qu'a l’extérieur de l'entreprise.
 # configuration
avec la commande (mkdir voip) creer un dossier quelconque; dans ce dossier, mettez les différents fichiers de config se trouvant ici https://github.com/mix92/HELLO/tree/master/VOIP Le fichier "start.sh" se trouvant sur github ne sert à rien et n'est là qu'en cas de refonte du fichier "Dockerfile"

Dans le shell, faites la commande
 docker build -t voip .

et ensuite

docker run --name=voip -d -p 5060:5060/tcp -p 5060:5060/udp -p 10001:10001/udp -p 10002:10002/udp -p 10003:10003/udp -p 10004:10004/udp -p 10005:10005/udp -p 10006:10006/udp -p 10007:10007/udp -p 10008:10008/udp -p 10009:10009/udp viop

Le système de voix par IP est maintenant lancé et vous pouvez maintenant communiqué par téléphone IP avec vos collègues.
# comment passer les appels 
Pour ce faire, il vous faut un appareil ou logiciel supportant le Protocol SIP. Par exemple, X-LITE. Lorsque l'application est lancée, vous devez créer un nouveau compte (softphone, account settings). Donnez le nom que vous souhaitez à ce compte. Sélectionnez le Protocol SIP. Dans "UserID", indiquez le numero de l'utilisateur. Le "Domaine" sera "79.137.38.240". Le mot de passe sera celui associé au compte choisi (passwd). Choisissez un Display Name (nom que les autres personnes verront). Enfin, "l'Authorization name" sera le même numéro que le "UserID". Clickez sur "OK". Vous êtes à présent connecté et vous pouvez maintenant appeler vos collègues par leur numéro dans la liste.

# LISTE DES NUMEROS DE BASE LOCAUX

1000 => Voicemail des secretaires

1001 => secretaire

2000=> Voicemail des ouvriers

2001 => ouvriers1

2002 => ouvriers2

3000 => Voicemail des comptables

3001 => comptable1

3002 => comptable2

3999 => Le premier comptable disponible

4000 => Voicemail des commerciaux

4001 => commercial1

4002 => commercial2

5000 => Voicemail des directeurs

5001 => directeur


