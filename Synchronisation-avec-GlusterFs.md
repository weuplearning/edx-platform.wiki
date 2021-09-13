# Synchronisation à partir d'un serveur distant

**Contexte** :  

Création d'un dossier edx-themes sur une brique d'un serveur de stockage GlusterFs (gluster2). Les dossiers edx-themes présents sur gluster1 et gluster2 seront synchronisé sur celui de serveur3. Les modifciations devront se faire exclusivement sur gluster 1 !

## Création d'un container sur Proxmox  

Sur le serveur physique : Create CT puis :  

* General : remplir HostName, Password, confirm password + **uncheck unpriviliegd container**
* Template : chosir le template
* Root Disk : Disk Size 100
* CPU : 1
* Memory : 4096 /4096
* Network : Bridge : vmbr2 (regarder le network du serveur physique), IPv4 : 172.16.5.131/12 (131 est le numéro de la vm, 5 numéro du serveur), Gateway : 172.16.5.1  
* DNS : 213.186.33.99 (voir le DNS du serveur physique)  

### Pour la connexion en SSH :  

On ne peut pas se connecter en SSH de manière standard sur un LXC, car l'accés via password est interdit pour l'utilisateur root (pour prévenir les attaques bruteforce). sur ProxMox sur dans la console du container :  

`nano /etc/ssh/sshd_config ` 

modifier `PermitRootLogin prohibit-password` => `PermitRootLogin yes`  

`service ssh restart`


## Création du pool de stockage redondant 

A partir de ce [lien](https://www.digitalocean.com/community/tutorials/how-to-create-a-redundant-storage-pool-using-glusterfs-on-ubuntu-20-04-fr), suivre les différentes étapes (gluster0 correspond à koa-prod, gluster1 à koa-prod2 et gluster2 à un lxc crée pour devenir le gluster-client)

Pour le lxc, mettre à jour :  
`apt-get update -y`  
`apt-get upgrade -y`  
`reboot`  

**Etape 1**  
**Etape 2** : installer les packages demandés sur le lxc  
+ warning sur le apt-get update sur les serveurs openedx :  
`W: GPG error: https://packages.elastic.co/elasticsearch/1.5/debian stable Release: The following signatures were invalid: 46095ACC8548582C1A2699A9D27D666CD88E42B4`  

C'est juste un warning, on peut l'ignorer car la version d'elasticsearch d'openedx n'est plus supportée . issue sur le slack (parties général et devops le 13/09/2021) et sur le forum openedx [forum openedx](https://discuss.openedx.org/t/error-with-apt-get-update-elasticsearch-signature-is-not-valid/5765)  

**Etape 3**   
**Etape 4**  

 Pour la synchronisation du dossier edx-themes :  
`sudo gluster volume create edx-themes replica 2 gluster0:/edx/app/edxapp/edx-themes gluster1:/edx/app/edxapp/edx-themes force`  

Etape 5 :  

`mkdir -p /gluster-storage/edx-themes`  
`sudo mount -t glusterfs gluster0:/volume1 /gluster-storage/edx-themes`    

Le lxc n'est pas configuré de base pour faire fonctionner gluster-client :    

`nano /var/log/glusterfs/gluster-storage-edx-themes.log`  
`0-glusterfs-fuse: cannot open /dev/fuse (No such file or directory)`  

Plus de étails sur ce [lien](https://www.octopuce.fr/glusterfs-systeme-de-fichier-reseau-synchronise-redondant/)  
 
Il y a des probleme de droit sur les container proxmox pour créer le fichier /dev/fuse :  
 
Faire un backup du lxc   
Stop le lxc  
Restore en cochant priviligied  
puis :  
 
`mknod /dev/fuse c 10 229`

Puis reproduire les étapes et restaurer le lxc en recochant unpriviligied

Etape 6  
Etape 7  

## Mise à jour des droits  

Risque d'erreur bateau à la fin de l'installation :  

`PermissionError: [Errno 13] Permission denied: Path('/edx/app/edxapp/edx-themes/.glusterfs')  `

Sur les 2 serveurs faire :  

`sudo chmod 775 /edx/app/edxapp/edx-themes/.glusterfs`






