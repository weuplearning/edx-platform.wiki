# Basculer un microsite vers un autre serveur pour test :

Se rendre sur le serveur rotonde

`ssh tic`  
`ssh rotonde`  
`cd /etc/nginx/sites-enabled/`  

## Pour koapprod :

Editer le fichier de config nginx:

`sudo nano koa-pprod-1`  

1. dans la liste de _server_name_, masquer l'url du site  
2. dans _koa-pprod-2 for testing_ 
    --> _server_name_ : ajouter l'url du site que l'on souhaite tester  

## Pour koa-prod

`sudo nano default_weup`   

### Pour basculer un microsite vers **koa-prod-2** 

dans _koa-prod-2 for testing_  -->  _server_name_ : ajouter l'url du site que l'on souhaite tester  

### Pour basculer tous les microsites vers **koa-prod-2** 

1. Dans la liste _server_name_, remplacer url de proxy_pass par celle du serveur,  
le faire également pour le studio tout en bas du fichier de config  
  
  
2. Puis `sudo service nginx configtest`   
  

3. Si **[OK]**  faire un reload  `sudo service nginx reload`  
