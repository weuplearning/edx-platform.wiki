# Installation d'une machine virtuelle sur ProxMox

## Configuration de la VM
* Géneral : **Name** : nom de la VM
* OS : **ISO image** : ubuntu-20.04.2-live-server-amd64.iso
* System : **Graphic card** : standard VGA
* Hard Disk : **Disk size (GiB)** : 50 (100 pour un environnement de prod)
* CPU : -
* Memory : **Memory (MiB)** : 10240
* Network : **Bridge** : vmbr2 + **DECOCHER LE FIREWALL** (pour l'instant)

## Lancement de la VM
* Clic droit sur la VM dans Proxmox : start
* Selectionner la console de la VM : 

### Installation Ubuntu
La navigation se fait au clavier, touche espace pour selectionner les menus déroulants

* Select language : English
* Keyboard configuration : French + identify keyboard
* Network connections : ens18 eth => Edit IPv4 
* IPv4 method : manual

#### Edit ens18 IPv4 configuration
Exemple pour la création de Koa-prod-8 sur le serveur ns3189238 : 

* Subnet : 172.16.0.0/12
* Adress : 172.16.5.138 (5 : numéro de serveur Proxmox et 138 : numéro de la VM)
* Gateway : 172.16.5.1
* Name servers :  213.186.33.99  

On peut s'inspirer de la configuration d'une VM déja créee :  

`sudo nano /etc/netplan/00-installer-config.yaml`

Puis Done jusqu'à Profile setup : 

* your name : Ubuntu
* your server's name : koa-prod-8
* pick a username : ubuntu
* choose a password : koaprod8

Puis : Install OpenSSH server

L'installation est terminée lors de l'affichage de _Install complete !_ et lorsque les update sont terminées : Elle dure environ 10 minutes
Ne pas tenir de runnig 'curtin hook' si le spinner tourne indéfiniment : [curtin hook bug](https://bugs.launchpad.net/subiquity/+bug/1912957)  

Puis **Reboot now** 



## Erreur lors de la création : 

Pour détruire la VM et en créer une autre :  
A faire avec précaution, surtout sur le cluster de Vm où elles sont toutes accessibles :  [remove VM](https://bobcares.com/blog/proxmox-delete-virtual-machine/)
 

***

# Installation d'Openedx  


## Connexion en SSH

Si Install OpenSSH server a bien été coché lors de l'installation d'ubuntu, la connexion se fait à partir de tic ou de la rotonde avec ssh ubuntu@172.5.16.138  

Sinon, il faut installer OpenSSH à la main sur le serveur  

Pour se connecter directement avec le nom de la VM (ex ssh koa-prod-8) :  

`nano ~/.ssh/config` et créer le fichier de configuration  

## Installation

Une fois connecté à la VM en SSH, suivre les différentes étapes sur ce lien : [documentation officielle](https://openedx.atlassian.net/wiki/spaces/OpenOPS/pages/1969455764/Koa+Native+Open+edX+platform+Ubuntu+20.04+64+bit+Installation)  

Pour l'étape 1, la variable à déclarer est : open-release/koa.3  
Pour l'étape 2, dans le cas de la création d'un serveur jumeau type app1/app2, on gardera l'url du serveur déjà existant (exemple : weup.in /studio.weup.in dans le cas de koa-prod). Sinon entrer un nouveau nom de domaine qui devra être fonctionnel au moment de l'installation. 

Autre lien vers une installation pas à pas : [blog.lawrencemcdaniel](https://blog.lawrencemcdaniel.com/open-edx-installation/#1)  

_L'installation dure environ 1 heure_ : elle s'achève avec ce type de message **Installation finished at 2021-07-09 12:43:15** 


## Erreurs possibles à l'installation 

### Erreur mysql : [lien](https://stackoverflow.com/questions/19658891/error-2002-hy000-cant-connect-to-local-mysql-server-through-socket-var-run)

`sudo apt-get purge mysql-server mysql-client`  
`sudo apt-get install mysql-server mysql-client`  
`sudo /etc/init.d/mysql restart`

### Erreur tmux
L'installation dans un tmux peut poser des soucis à l'installation ! Si c'est le cas refaire l'installation sans tmux.

### Erreur NO_PUBKEY  

`fatal: [localhost]: FAILED! => {"changed": false, "msg": "Failed to update apt cache: W:Updating from such a repository can't be done securely, and is therefore disabled by default., W:See apt-secure(8) manpage for repository creation and user configuration details., W:GPG error: http://repo.mysql.com/apt//ubuntu bionic InRelease: The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 467B942D3A79BD29, E:The repository 'http://repo.mysql.com/apt//ubuntu bionic InRelease' is not signed."`  

faire :  

`apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 467B942D3A79BD29`  

### Erreur certs

`fatal: [localhost]: FAILED! => {"changed": false, "cmd": "/edx/app/supervisor/venvs/supervisor/bin/supervisorctl -c /edx/app/supervisor/supervisord.conf start certs", "msg": "", "rc": 7, "stderr": "", "stderr_lines": [], "stdout": "certs: ERROR (spawn error)\n",  `
ou  
`fatal: [localhost]: FAILED! => {"changed": false, "msg": "certs: ERROR (already started)\n"}`  

Voir les logs sur   

`/edx/var/log/supervisor/certs-stderr.log`  

qui indique de nombreuses erreurs sur ce fichier :  

`/edx/app/certs/venvs/certs/lib/python3.8/site-packages/path.py`  

Solution : récupérer le même fichier déjà existant sur un autre serveur et le remplacer.   

### Erreur "No space left on device"
 
`df -h` dans le terminal pour connaitre l'espace disque  

Si :  

/dev/mapper/ubuntu--vg-ubuntu--lv   49G   23G   24G  100% /

Etendre l'espace disque avec la commande suivante :  

`sudo lvextend -rl +100%FREE /dev/mapper/ubuntu--vg-ubuntu--lv`  
  
[détails sur stackoverflow](https://askubuntu.com/questions/1090773/understanding-free-space-volumes-on-ubuntu)


***

# Connexion à Openedx

## Déployer un microsite 

Suivre l'étape 1 de la [procédure de déploiment de microsite ](https://github.com/weuplearning/edx-platform/wiki/D%C3%A9ployer-et-personnaliser-un-nouveau-microsite)  en renseignant l'adresse IP de la plate-forme.

### Cas particulier : Rotonde

Lors de l'étape 1 de la procédure de déploiement de microsite, renseigner l'ip de la rotonde.  
Sur la rotonde, : /etc/nginx/ , créer un fichier de configuration qui va récupérer l'url du site et renvoyer vers la VM nouvellement créée.  

pour pprod :   koa-pprod-1  

pour prod : default_weup  

[Création d'un fichier de configuration sur nginx](https://openclassrooms.com/fr/courses/4425101-deployez-une-application-django/4688553-utilisez-le-serveur-http-nginx) partie : mise en application  

### certificat SSL
Il est nécessaire de créer un certificat SSL sur notre serveur pour pouvoir se connecter en https :  

La procédure décrite dans [méthodes utiles :  Set https on a dev server](https://docs.google.com/document/d/1dLtcTkGiv-ZvDDFj12PY-Fqs3mwSQ2AQAAINk6LDq_A/edit) est normalement suffisante. Sinon, il faut générer de nouvelles clés : [how-to-create-a-self-signed-ssl-certificate](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-nginx-in-ubuntu-16-04)  

Pour le SSL du studio, il faudra probablement s'inspirer de ce qui a été fait sur koa-prod :  

`        listen 18010 ssl;`   
        `include snippets/snakeoil.conf;`   

        `server_name studio.weup.in;`


# Configuration de la plateforme

1. Tester la connexion avec l'url renseignée lors du déploiement
2. Vérification des modules
3. Création d'un compte superutilisateur, et test de connexion à l'espace django admin

=> Etape III et IV de [l'installation pas à pas](https://blog.lawrencemcdaniel.com/open-edx-installation/#1)

## Mise en place du multisite

### Création du dossier edx-themes  

`sudo -H -u edxapp bash ` 

`cd /edx/app/edxapp  `

`mkdir edx-themes`


### Modification de lms.yml 

`sudo nano /edx/etc/lms.yml  `

`DEFAULT_SITE_THEME: 'default'  `

`ENABLE_COMPREHENSIVE_THEMING: true  `

`COMPREHENSIVE_THEME_DIRS:  `
`- '/edx/app/edxapp/edx-themes'`  

Plus de détail sur le : [blog.lawrencemcdaniel](https://blog.lawrencemcdaniel.com/open-edx-custom-theming-tutorial/)  

### Synchroniser avec le repo git edx-themes de weup

Suivre à partir de l'étape 2 du déploiement de microsite : [wiki déploiement](https://github.com/weuplearning/edx-platform/wiki/D%C3%A9ployer-et-personnaliser-un-nouveau-microsite)  

_Le processus est parfois un peu long à se mettre en place, il faut recharger la page si besoin _ 


## Synchronisation avec edx-plateform

### Synchroniser avec le repo git edx-plateform de weup  

Contrairement à ficus, le repo git de edx-plateform est forké, ce qui explique pour quoi on utilise git push upstream au lieu de git push origin. Lancer la commande suivante :   

`cd /edx/app/edxapp/edx-platform/`   
`sudo git remote add upstream https://github.com/weuplearning/edx-platform.git -f`  

Plus d'infos sur [docs.github.com](https://docs.github.com/en/github/collaborating-with-pull-requests/working-with-forks/configuring-a-remote-for-a-fork) et [atlassian.com](https://www.atlassian.com/fr/git/tutorials/syncing)
  
### Lancement du script de déploiement  

`source /edx/app/edxapp/edxapp_env`  
`cd /edx/app/edxapp/edx-platform`  
`sudo chown -R edxapp:ubuntu /edx/app/edxapp/edx-platform`  
`sudo chown -R edxapp:ubuntu /edx/app/edxapp/edx-themes`  
`sudo -E -H -u edxapp env "PATH=$PATH" git stash -u`  
`sudo -E -H -u edxapp env "PATH=$PATH" git checkout weup_master`  
`sudo -E -H -u edxapp env "PATH=$PATH" git pull upstream weup_master`  
`sudo -E -H -u edxapp env "PATH=$PATH" /edx/app/edxapp/venvs/edxapp/bin/paver i18n_fastgenerate`  
`sudo -E -H -u edxapp env "PATH=$PATH" /edx/app/edxapp/venvs/edxapp/bin/python manage.py lms compilejsi18n`  
`sudo -E -H -u edxapp env "PATH=$PATH" /edx/app/edxapp/venvs/edxapp/bin/python manage.py cms compilejsi18n`  
`sudo -E -H -u edxapp env "PATH=$PATH" /edx/app/edxapp/venvs/edxapp/bin/paver update_assets lms --settings=production`  
`sudo -E -H -u edxapp env "PATH=$PATH" /edx/app/edxapp/venvs/edxapp/bin/paver update_assets cms --settings=production`  
`sudo /edx/bin/supervisorctl restart lms: cms: edxapp_worker:`  

### Problèmes possibles

**errno: -13**  :  

`Error: EACCES: permission denied, open '/edx/var/edxapp/staticfiles/webpack-stats.json'`  
Le dossier staticfiles et son contenu est en root:  

`sudo chown -R edxapp:edxapp /edx/var/edxapp/staticfiles/ `

**ModuleNotFoundError** : installer le module avec pip install (procédure documentée dans méthodes utiles)  

Après la première mise à jour d'edx-plateform, la BDD ne sera pas probablement plus à jour des modèles Django. Si un messager d'erreur de ce type apparait dans les logs :  

**django.db.utils.OperationalError: (1054, "Unknown column 'auth_userprofile.custom_field' in 'field list'")**  

Il faudra faire une migration : [weup/migrations](https://github.com/weuplearning/edx-platform/wiki/Migrations)  

### Activation de la complétion  

Aller sur <plateforme_url>/admin/waffle/switch/ => add switch => completion.enable_completion_tracking  

Plus d'infos sur ce [lien](https://www.appsembler.com/blog/open-edx-hawthorn/)

### Activation du forum  

Le soucis est sensé être corrigé sur la dernière version de koa, mais si le forum n'est pas actif de base, suivre les informations sur ce [lien](https://discuss.openedx.org/t/discussion-forum-not-working/1713/11)  

### Activation des scorm 

`sudo -H -u edxapp bash`    
`source /edx/app/edxapp/edxapp_env`   
`cd ~/edx-platform`    
`pip install openedx-scorm-xblock==11.2.1`       

Puis dans /edx/etc/lms.yml and /edx/etc/studio.yml, remplacer   

`X_FRAME_OPTIONS: DENY ` 

par :  

`X_FRAME_OPTIONS: SAMEORIGIN`






