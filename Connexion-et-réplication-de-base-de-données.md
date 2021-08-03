# Mysql

## Connexion de serveur 2 sur la base de donnée mysql de serveur 1 

**Contexte** : les serveur app1 et app2 de ficus sont connectés à une même base de donnée située sur un serveur externe. Dans le cas de Koa, le serveur de koa-prod-2 sera connecté à la bdd de koa-prod1.  

Une procédure similaire est détaillée sur le blog de [lawrence mcdaniels](https://blog.lawrencemcdaniel.com/scaling-mysql-for-open-edx/#step-1)  

L'étape II.4 se fait sur le serveur 1.  
Si pas de mot de passe root, faire : `sudo mysql`  

Ne pas faire l'étape II.5 !  

L'étape III se fait sur le serveur 2. Il faut bien penser à modifier les valeurs de 'HOST' et de 'PASSWORD' si la VM de serveur 2 n'est pas un clone serveur 1.  
  
Pour la modification des privilèges des user edxapp001 et xqueu001 :  

`show grants for 'edxapp001'@'%';`  

accorder les privilèges de connexion à un user :   

`GRANT ALL PRIVILEGES ON * . * TO 'edxapp001'@'%';`  
`GRANT ALL PRIVILEGES ON * . * TO 'xqueue001'@'%';`  
`exit`  
`sudo service mysql restart`  

Puis étape V  

Pour tester le fonctionnement : connexion à django admin du serveur 2 avec les identifiants de serveur 1. 

## Réplication de base de BDD mysql master /master

# MongoDB
 
## Connexion de serveur 2 sur la base de donnée mmongo de serveur 1 


