### Création et paramétrages de base du Microsite
#### 1. Créer le domaine sur lb0 :
`ssh tic` \
`ssh lb0` \
`sudo ./deploySSL_v2.sh <platform_ip> https <microsite_name>.<platform_domain> www.<microsite_name>.<platform_domain>`

Par exemple, pour créer une plateforme nommée _Yoann_ sur qualif:
`sudo ./deploySSL_v2.sh 178.33.109.213 https yoann.koa.qualif.dev www.yoann.koa.qualif.dev`

#### 2. Créer le dossier dans edx-themes :
`mkdir /edx/app/edxapp/edx-themes/<microsite_name>`

#### 3. Depuis l'admin Django, créer les instances suivantes :
_En s'inspirant de microsites existants._
* SiteConfiguration
* Site
* SiteTheme

### Personnalisation du microsite (theming):
[Documentation Open EDX](https://edx.readthedocs.io/projects/edx-installing-configuring-and-running/en/open-release-koa.master/configuration/changing_appearance/theming/create_theme.html)

* Se rendre dans le thème du microsite, précédemment créé : \
`cd /edx/app/edxapp/edx-themes/<microsite_name>`

_Il est donc possible de personnaliser le style, les templates et images a partir de ce dossier, en respectant certaines règles._

#### 1. Personnalisation des couleurs / fonts / images :


