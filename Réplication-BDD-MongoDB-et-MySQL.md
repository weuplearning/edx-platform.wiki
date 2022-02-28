
I. Réplication de BDD mongo primary / secondary
1. Installer MongoDB 3.6.23

apt install gnupg
wget -qO - https://www.mongodb.org/static/pgp/server-3.6.asc | sudo apt-key add -
echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu bionic/mongodb-org/3.6 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.6.list
sudo apt-get update
sudo apt-get install -y mongodb-org
sudo apt-get install -y mongodb-org=3.6.23 mongodb-org-server=3.6.23 mongodb-org-shell=3.6.23 mongodb-org-mongos=3.6.23 mongodb-org-tools=3.6.23
echo "mongodb-org hold" | sudo dpkg --set-selections
echo "mongodb-org-server hold" | sudo dpkg --set-selections
echo "mongodb-org-shell hold" | sudo dpkg --set-selections
echo "mongodb-org-mongos hold" | sudo dpkg --set-selections
echo "mongodb-org-tools hold" | sudo dpkg --set-selections
2. Configurer la réplication

nano /etc/mongod.conf

ajouter aux lignes :

bind_Ip: 127.0.0.1 ---> bind_Ip: 127.0.0.1, <adresse ip de cette machine>
#replication:          ---> replication :
                                             replSetName: <nom du replication set>

Sauvegarder et quitter le fichier.
3. Si on installe une VM\serveur qui n'a pas OpenEDX d'installé alors écrire : Sinon passer l'étape suivante.

mkdir -p /data/db
mongod --fork --logpath /var/log/mongod.log -f /etc/mongod.conf

Si l'arbitre est sur le même serveur que le secondary alors sur le secondary il faut taper :

mongod --fork --logpath /var/log/mongod2.log --port 27018 --replSet <nom du replication set> --bind_ip <adresse ip du secondary>
4. Sur le serveur que l'on veux comme Primary :

mongo
rs.initiate()
rs.add('<adresse IP du serveur secondary>')

ATTENTION : si l'arbitre est sur le même serveur que le secondary ne pas oublié de rajouter le port :
rs.addArb('<adresse IP du serveur Arbitre>:27018')
exit
5. Sur le/les serveur.s Secondary :

mongo
rs.secondaryOk()
6. Pour changer le nom du "replication set" (Changer le replication set) :

systemctl stop mongod
nano /etc/mongod.conf

Commanter les lignes :

replication: ---> #replication:
replSetName: <Le nom du replication set> ---> # replSetName: <Le nom du replication set>

Sauvegarder et quitter.

systemctl start mongod
mongo
use local;
db.dropDatabase()
exit
systemctl stop mongod

Réouvrir le fichier /etc/mongod.conf :

nano /etc/mongod.conf

Décommanter les deux lignes commenter précédemment:

#replication: ---> replication:
# replSetName: <Le nom du replication set> ---> replSetName: <Le nom du replication set>

Sauvegarder et quitter.

systemctl start mongod
Erreurs possibles :

Si ce message arrive quand on fait rs.add() il faut vérifier la version de la machine qu'on essaye d'ajouter et de la machine "primary" :

{
     "ok" : 0,
     "errmsg" : "Quorum check failed because not enough voting nodes responded; required 2 but only the following 1 voting nodes
responded: 172.16.4.129:27017; the following nodes did not respond affirmatively: 172.16.5.132:27017 failed with Server min and max wire
version are incompatible (7,7) with client min wire version (6,6)",
     "code" : 74,
     "codeName" : "NodeNotFound",
     "operationTime" : Timestamp(1632902466, 1),
     "$clusterTime" : {
           "clusterTime" : Timestamp(1632902466, 1),
           "signature" : {
             "hash" : BinData(0,"AAAAAAAAAAAAAAAAAAAAAAAAAAA="),
             "keyId" : NumberLong(0)
          }
     }
}

Si MongoDb ne veux pas se lancer car Failed global initialization: FileNotOpen: Failed to open "/var/log/mongodb/mongod.log" :

    mongod.service - MongoDB Database Server
       Loaded: loaded (/lib/systemd/system/mongod.service; enabled; vendor preset: enabled)
         Active: failed (Result: exit-code) since Wed 2021-09-29 11:31:42 UTC; 1s ago
          Docs: https://docs.mongodb.org/manual
      Process: 13441 ExecStart=/usr/bin/mongod --config /etc/mongod.conf (code=exited, status=1/FAILURE)
    Main PID: 13441 (code=exited, status=1/FAILURE)

Sep 29 11:31:42 db-pprod-replica-koa2 systemd[1]: Started MongoDB Database Server.
Sep 29 11:31:42 db-pprod-replica-koa2 mongod[13441]: 2021-09-29T11:31:42.196+0000 F CONTROL [main] Failed global initialization:
FileNotOpen: Failed to open "/var/log/mongodb/mongod.log"
Sep 29 11:31:42 db-pprod-replica-koa2 systemd[1]: mongod.service: Main process exited, code=exited, status=1/FAILURE
Sep 29 11:31:42 db-pprod-replica-koa2 systemd[1]: mongod.service: Failed with result 'exit-code'

Alors :

chown mongodb:mongodb /var/log/mongodb/mongodb.log

Après un reboot il faut taper ces commandes :

mongod --fork --logpath /var/log/mongod.log -f /etc/mongod.conf
mongod --fork --logpath /var/log/mongod2.log --port 27018 --replSet <nom du replication set> --bind_ip <adresse ip du secondary>

Pour passer un Primary en Secondary :

mongo
rs.stepDown()
Pour effacer MongoDB :

sudo apt purge mongo*
sudo apt autoremove
II. Réplication de base de BDD mysql master / master
1. Installer mysql :

apt-get install mysql-server mysql-client
2. Configurer mysql :

Sur serveur A et B :

nano /etc/mysql/mysql.conf.d/mysqld.cnf

changer ces lignes :

bind-address = 127.0.0.1
#mysqlx-bind-address = 127.0.0.1
#server-id = 1
#log_bin = /var/log/mysql/mysql-bin.log


bind-address = "adresse du serveur"
mysqlx-bind-address = 127.0.0.1
server-id = (1 sur serveur A et 2 sur serveur B)
log_bin = /var/log/mysql/mysql-bin.log

Sauvegarder et quitter.

systemctl restart mysql
systemctl status mysql
mysql
create user '<choisir un nom pour l'utilisateur de réplication>'@'%' identified by '<choisir un mot de passe pour l'utilisateur de réplication>';
grant replication slave on *.* to '<nom de l'utilisateur>'@'%';

Utiliser le même nom et mot de passe d'utilisateur sur les deux serveurs.

Sur serveur A :

show master status;

Noter le numéro sous 'position', et le nom sous 'File'.

Sur serveur B :

stop slave;
CHANGE MASTER TO GET_MASTER_PUBLIC_KEY=1;

Noter le nombre de Warnings.

SET GLOBAL SQL_SLAVE_SKIP_COUNTER = <Le nombre de warnings>;
CHANGE MASTER TO MASTER_HOST = '<adresse IP du serveur A>', MASTER_USER = '<Nom de l'utilisateur de réplication>', MASTER_PASSWORD = '<mot de passe de l'utilisateur de réplication>', MASTER_LOG_FILE = '<Nom noté du serveur A>', MASTER_LOG_POS = <numéro noté du serveur A>;
start slave;
show master status;

Noter le numéro sous 'position', et le nom sous 'File'.

Sur serveur A :

stop slave;
CHANGE MASTER TO GET_MASTER_PUBLIC_KEY=1;

Noter le nombre de Warnings.

SET GLOBAL SQL_SLAVE_SKIP_COUNTER = <Le nombre de warnings>;
CHANGE MASTER TO MASTER_HOST = '<adresse IP du serveur B>', MASTER_USER = '<Nom de l'utilisateur de réplication>', MASTER_PASSWORD = '<mot de passe de l'utilisateur de réplication>', MASTER_LOG_FILE = '<Nom noté du serveur B>', MASTER_LOG_POS = (numéro noté du serveur B);
start slave;
3. Tester la réplication :

Sur serveur A :

create database example;

create table example.dummy (`id` varchar(10));

Sur serveur B :

show tables in example;

Si cela s'affiche comme ça tout est bon :

+----------------------------+
|   Tables_in_example |
+----------------------------+
|   dummy                    |
+----------------------------+
1 row in set (0.00 sec)

Refaire cette manip mais en commençant par le serveur B et en terminant sur le serveur A, pour tester la réplication dans l'autre sens.
Erreurs possibles/Debugage :

1. Si la réplication ne marche pas, écrire show slave status \G; :

Si alors ces deux lignes s'affiche comme ça :

Slave_IO_Running: Yes
Slave_SQL_Running: NO

Alors :

stop slave;
SET GLOBAL SQL_SLAVE_SKIP_COUNTER = 1; (=1 ou plus si nécéssaire) [nombre d'action que slave va skip]
ATTENTION : si le nombre dépasse le nécessaire alors certaines action ne se ferons pas par le slave!!!
start slave;

2. Si il y a des problèmes a lancer le slave start slave; avec cette erreur :

ERROR 1201 (HY000): Could not initialize master info structure; more error messages can be found in the MySQL error log

alors essayer reset slave;

3. Si lors d'installation on rencontre cette erreur :

Errors were encountered while processing:
   mysql-server-8.0

Alors :

pkill mysql          Sur le même serveur depuis un autre terminal.
Pour effacer MySQL :

sudo apt purge mysql*
sudo apt autoremove