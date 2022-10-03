### Création et paramétrages de base du Microsite
#### 1. Créer le domaine sur lb0 :
`ssh tic` \
`ssh lb0` \
`sudo ./deploySSL_v2.sh <platform_ip> https <microsite_name>.<platform_domain> www.<microsite_name>.<platform_domain>`

Par exemple, pour créer une plateforme nommée _Loveboating_ sur qualif:  
`sudo ./deploySSL_v2.sh 178.33.109.213 https loveboating.koa.qualif.dev www.loveboating.koa.qualif.dev`

#### 2. Créer le dossier dans edx-themes :
`sudo mkdir /edx/app/edxapp/edx-themes/<microsite_name>`\
##### Puis on change les droits du répertoire en question pour eviter des problèmes par la suite :
`sudo chown edxapp:ubuntu <microsite_name>/`\
`sudo chmod 775 <microsite_name>/`\
_(On peut vérifier que les droits sont bien alignés avec les autres dossiers microsite en faisant `ls -l`\ dans le répertoire des microsites)_
##### Puis on se place dans le répertoire du microsite créé :
`cd /edx/app/edxapp/edx-themes/<microsite_name>`\
`git init`\
`git remote add origin https://tmabase:<token>@github.com/weuplearning/edx-themes.git`\
`git checkout -b <microsite_name>`

#### 3. Depuis l'admin Django, créer les instances suivantes :
_En s'inspirant de microsites existants._
* Site
* SiteConfiguration
* SiteTheme  

Depuis la correction des problèmes de loader edx (voir [wiki](https://github.com/weuplearning/edx-platform/wiki/Processus-de-loader-des-th%C3%A8mes-edx)), créer le dossier course-experience et les templates html suivants :  

Récupérer dans `/edx/app/edxapp/edx-platform/openedx/features/course_experience/templates/course_experience/` les templates suivants :  
* course-dates-fragment.html
* course-messages-fragment.html
* course-sock-fragment.html
* course-outline-fragment.html
* course-home-fragment.html

`mkdir -p /edx/app/edxapp/edx-themes/<microsite_name>/lms/templates/course_experience`  

Et coller les templates dans ce dossier  
  
_exemple_:  
`cp /edx/app/edxapp/edx-platform/openedx/features/course_experience/templates/course_experience/course-dates-fragment.html /edx/app/edxapp/edx-themes/<microsite_name>/lms/templates/course_experience`

#### 4. Mail d'inscription via le wul_dashboard  
S'inspirer de :  

`/edx/app/edxapp/edx-themes/deeptechforbusiness/lms/templates/instructor/edx_ace`  

et copier/coller les fichiers dans le nouveau microsite

### Personnalisation du microsite (theming):
[Documentation Open EDX](https://edx.readthedocs.io/projects/edx-installing-configuring-and-running/en/open-release-koa.master/configuration/changing_appearance/theming/create_theme.html)

* Se rendre dans le thème du microsite, précédemment créé : \
`cd /edx/app/edxapp/edx-themes/<microsite_name>`

_Il est donc possible de personnaliser le style, les templates et images d'un microsite à partir de ce dossier, en respectant certaines règles d'arborescence._

#### 1. Personnalisation des couleurs / fonts / images :
_Documentation sur le theming [Bootstrap](https://getbootstrap.com/docs/4.1/getting-started/theming/)_

* Les fonts et couleurs sont déclarées dans des variables _.scss_ au sein du fichier suivant: \
`/edx/app/edxapp/edx-platform/lms/static/sass/partials/lms/theme/_variables-v1.scss`

* Il est possible d'overrider les valeurs de ces variables par de nouvelles couleurs / fonts en éditant ce fichier : \
`/edx/app/edxapp/edx-platform/lms/static/sass/partials/lms/theme/_variables.scss`

* Cependant, afin de n'appliquer ces modifications **qu'au microsite concerné**, il est possible de recréer cette arborescence de la manière suivante : \
 `/edx/app/edxapp/edx-themes/<microsite_name>/lms/static/sass/partials/lms/theme/_variables.scss`

_Exemple avec le microsite [bmd](https://github.com/weuplearning/edx-themes/blob/bmd/lms/static/sass/partials/lms/theme/_variables.scss)_

* Toute modification de fichiers scss, impliquera une compilation de ces fichiers en css : \
_Il est possible de compiler uniquement les statics du microsite en question via le paramètre `--themes`_

`sudo -H -u edxapp bash`\
`cd ~/edx-platform`\
`source /edx/app/edxapp/edxapp_env`\
`paver update_assets lms --settings=production --themes=<microsite_name>`\
`exit`\
`sudo /edx/bin/supervisorctl restart lms:`

version courte : \
`sudo -H -u edxapp bash`\
`cd ~/edx-platform && source /edx/app/edxapp/edxapp_env && paver update_assets lms --settings=production --themes=<microsite_name> && exit`  
`sudo /edx/bin/supervisorctl restart lms:`

* L'ajout de nouvelles images se fait dans le dossier suivant:
`/edx/app/edxapp/edx-themes/<microsite_name>/lms/static/images`

_Et nécessite également une compilation._

#### 2. Personnalisation des templates html :

* Les templates à modifier doivent être placés dans le dossier `/edx/app/edxapp/edx-themes/<microsite_name>/lms/templates`, en respectant leur arborescence depuis le dossier templates du fichier original:

Par exemple, pour modifier le fichier : \
`/edx/app/edxapp/edx-platform/openedx/features/course_experience/templates/course_experience/course-home-fragment.html`

Il suffit de créer le fichier: \
`/edx/app/edxapp/edx-themes/<microsite_name>/lms/templates/course_experience/course-home-fragment.html`  

#### 2. Personnalisation des fichiers css et js :  

* CSS :  
dans static créer un dossier css/extra  
`<link rel="stylesheet" type="text/css" href="${static.url('<microsite_name>/css/extra/<file_name>.css')}" />`  

* JS :  
Dans static créer un dossier js  
`<script src="${static.url('<microsite_name>/js/<file_name>.js')}"></script>`  

* Dashboard :  
Dans static créer un dossier wul_apps  
`<script src="${static.url('<microsite_name>/js/<hash_name>.js')}"></script>` 



