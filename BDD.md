# introduction
MySQL est un système de gestion de bases de données relationnelles (SGBDR); Dans le cadre du projet WoodyToys, MySQL est utilisé comme base de donnée du site b2b.donc pour dire il faut connecté le site b2b à une base de donnée 
# configuration
déjà pour faire simple j'ai mit dans le docker docker file  du web le php5 et l’interpréteur php ceci dit il suffit actuellement de faire la connexion avec le site recommander donc b2b
c'est aussi  simple que facile
//installation de l'image mysql server dans un container dédié.
//nom de la database "bdd", password de root "0000", port exposé à l'extérieur "733",port coté docker "3306" 

    docker run --name bdd -d -e MYSQL_ROOT_PASSWORD=0000 -p 733:733 mysql:latest

//Exécution de mysql server en ligne de commande à l'intérieur de notre container

    docker exec -it bdd /bin/bash

//Connection à la base de donnée avec le compte root

    mysql -uroot -p0000

//pour voir les bases de donnees 
show databases;
 

//creation d'une base de donnée intitulée "groupe13"

    create database wt13;

//Utilisation de la database "groupe13"

    use wt13;
 
//Création d'une table "btb" contenant trois champ id, nom, categories
 
    create table btb(id int,  nom varchar(20), categories varchar(16));

//Insertion de valeurs dans noter db

    insert into btb ( id, nom, categories) values(1 ,"Matchbox", "un"),(2, "Jokari","deux"),(3, "Minichamps","trois");
    insert into btb(id, nom, categories) values(4, "tsameza", "quatre");

//pour afficher les informations de la table
select * from btb;

pour avoir les information sur un conteneur la comande est la suivante

docker inspect le_nom_du_conteneur pour avoir l'adresse ip
172.17.0.4 c'est l'adresse ip du mon mysql que je vais utiliser pour faire la connexion avec ma base de donnes

installer l’interpréteur php   apt-get install php5-cli
# connexion avec le site b2b 
<?php       
try{
 
$dbh = new PDO('mysql:host=172.17.0.4;dbname=wt13', 'root', '0000');
   
   foreach($dbh->query('SELECT * from btb') as $row) {
        print_r($row);
    }
    $dbh = null;
} catch (PDOException $e) {
    print "Erreur !: " . $e->getMessage() . "<br/>";
    die();
}
?>

 