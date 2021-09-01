# Synchronisation à partir d'un serveur distant

**Contexte** :  

Création d'un dossier edx-themes sur une brique d'un serveur de stockage GlusterFs (serveur3). Les dossiers edx-themes présents sur serveur1 et serveur2 seront synchronisé sur celui de serveur3.  

## Création d'un container sur Proxmox  

Sur le serveur physique : Create CT puis :  

* General : remplir HostName, Password, confirm password
* Template : chosir le template
* Root Disk : Disk Size 50
* CPU : 1
* Memory : 4096 /4096
* Network : Bridge : vmbr2 (regarder le network du serveur physique), IPv4 : 172.16.5.131/12 (131 est le numéro de la vm, 5 numéro du serveur), Gateway : 172.16.5.1  
* DNS : 213.186.33.99 (voir le DNS du serveur physique)  

### Pour la connexion en SSH :  

On ne peut pas se connecter en SSH de manière standard sur un LXC, car l'accés via password est interdit pour l'utilisateur root (pour prévenir les attaques bruteforce). sur ProxMox sur dans la console du container :  

`nano /etc/ssh/sshd_config ` 

modifier `PermitRootLogin prohibit-password` => `PermitRootLogin yes`  

`service ssh restart`





