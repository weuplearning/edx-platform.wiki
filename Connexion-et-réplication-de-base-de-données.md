# Mysql

## Connexion de serveur 2 sur la base de donnée mysql de serveur 1 

**Contexte** : les serveur app1 et app2 de ficus sont connectés à une même base de donnée située sur un serveur externe. Dans le cas de Koa, le serveur de koa-prod-2 sera connecté à la bdd de koa-prod1.  

Une procédure similaire est détaillée sur le blog de [lawrence mcdaniels](https://blog.lawrencemcdaniel.com/scaling-mysql-for-open-edx/#step-1)  

L'étape II.4 se fait sur le serveur 1.  
Si pas de mot de passe root, faire : `sudo mysql`  

Ne pas faire l'étape II.5 !   

exemple de connexion pour koa-pprod-2 sur koa-pprod-1 :   

`mysql -h 172.16.4.129 -u edxapp001 -po4vt3zqOl8jsB2WduXKrU2FzsAI2rfJtBHS`  

L'étape III se fait sur le serveur 2. Il faut bien penser à modifier les valeurs de 'HOST' et de 'PASSWORD' si la VM de serveur 2 n'est pas un clone serveur 1.  
  
Pour la modification des privilèges des user edxapp001 et xqueu001 :  

`show grants for 'edxapp001'@'%';`  

accorder les privilèges de connexion à un user :   

`GRANT ALL PRIVILEGES ON * . * TO 'edxapp001'@'%';`  
`GRANT ALL PRIVILEGES ON * . * TO 'xqueue001'@'%';`  
`GRANT ALL PRIVILEGES ON * . * TO 'edxapp_cmsh001'@'%';`   
`exit`  
`sudo service mysql restart`  

Puis étape V  

Pour tester le fonctionnement : connexion à django admin du serveur 2 avec les identifiants de serveur 1. 

## Réplication de base de BDD mysql master / master

# MongoDB
 
## Connexion de serveur 2 sur la base de donnée mongo de serveur 1  

Toujours sur le blog de [lwarence mcdaniels](https://blog.lawrencemcdaniel.com/scaling-mongodb-for-open-edx/):   

L'étape II.4 se fait sur le serveur 1   

Exemple: pour se connecter à la base MongoDB de koa-pprod1 depuis koa-pprod2 :  

`mongo --port 27017 --host 172.16.4.129 -u admin -p 0CCoOQYv06KkVJtY1OQxhIbirmNHLeUSkJT --authenticationDatabase admin`   

my-password.yml se trouve à la racine : `cd ~`   

Ne pas faire II.5  

Pour la partie III, si serveur 2 n'est pas un clone de serveur 1 il faudra mettre à jour 'host' et 'password', IDEM pour la vairable MONGOHQ_URL.  

## Réplication de BDD mongo primary / secondary 


