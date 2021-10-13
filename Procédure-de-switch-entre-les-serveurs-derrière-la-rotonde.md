        `ssh tic`  
	`ssh rotonde`  
	`sudo /etc/nginx/sites-enable`   

# 	basculer un site vers le 2e serveur pour test :

## 	pour koapprod :

        `sudo nano koa-pprod-1`   
	dans la liste de server_name, masquer l'url du site  

	dans #koa-pprod-2 for testing 
	server_name : ajouter l'url du site que l'on souhaite tester  

## 	pour koa-prod
        `sudo nano default_weup`    
	dans #koa-prod-2 for testing  
	server_name : ajouter l'url du site que l'on souhaite tester  

	Pour basculer tous les sites vers les 2e serveur de test 

	partie server_name, remplacer url de proxy_pass par celle du 2e serveur,  
	le faire également pour le studio tout en bas du fichier de config  
  


	puis  
	`sudo service nginx configtest`   

	Si OK :  

	`sudo service nginx reload`  