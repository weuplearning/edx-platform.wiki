Un problème a été identifié sur le fichier `course-home-fragment.html` situé dans 
`/edx/app/edxapp/edx-platform/openedx/features/course_experience/templates/course_experience`
ou
`/edx/app/edxapp/edx-themes/<microsite>/lms/templates/course_experience`

Au chargement de la page à l'url :  `https://<microsite>.koa.qualif.dev/courses/<course_id>/course/`
On remarquait que le template `course-home-fragment.htm`l chargé n'était pas toujours celui correspondant au microsite (ex : le template course-home-fragment de likincities était chargé lorsqu'on se rendait sur l'url : `https://bmd.koa.qualif.dev/courses/course-v1:bmd+bmd001+SP/course/`

Il est très possible que le problème puisse concerner d'autres templates sans que l'on ait pu le remarquer car ils n'étaient pas encore utilisés sur nos plateformes. 

## Origine du problème
Le problème se trouve dans le fichier `makoloader.py` situé dans :
` /edx/app/edxapp/edx-platform/common/djangoapps/edxmako/`

dans la méthode `load_template_source()`
` for origin in self.base_loader.get_template_sources(template_name):`

**documentation :** https://docs.djangoproject.com/fr/3.2/ref/templates/api/

La variable `origin` renvoit un chemin d'accés aléatoire.

## Fix
recréer un chemin d'accès dans la variable `origin_patch` dans le même format en utilisant plutôt la méthode `get_theme_template_sources()`
methode qu'on trouve dans le repo edx :
` /edx/app/edxapp/edx-platform/openedx/core/djangoapps/theming/template_loaders.py`

`origin_patch = self.base_loader.get_theme_template_sources()[0] + "/" + template_name`

Et récupérer une string correspondant au contenu du template html dans la variable `source_patch`

` source_patch = open(origin_patch).read()`

On return le resultat de ces 2 variables sous forme de tuple dans un `try/except`

`return source_patch, origin_patch`

Si une erreur est levée (au cas où par exemple le template n'existe pas dans le dossier spécifié, car sur koa on ne recrée pas l'ensemble des templates html à la création d'un microsite contrairement à ce qui se faisait sur ficus) on return le tuples des valeurs d'origine de la méthode (qui était finalement opérationnelle dans la majorité des cas de figure) :

` return self.base_loader.get_contents(origin), origin # old version dimitri:19/05/2021`

**Numéro de commit :** 1b026852af07e088b8285a3ddd6014c12113d623

