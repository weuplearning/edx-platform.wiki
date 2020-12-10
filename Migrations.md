# Migrations
## On devstack

Log into your devstack shell :

For **LMS** : `make dev.shell.lms`

For **CMS** : `make dev.shell.studio`

And make sure you are in **edx-platform** directory :\
`cd /edx/app/edxapp/edx-platform`

Create your app migrations with **makemigrations** command :\
`./manage.py lms makemigrations <app_name> --settings=devstack_docker`

For example, if you modified a model from 'student' app :\
`./manage.py lms makemigrations student --settings=devstack_docker`

Once your migration have successfully been created, you need to run it with **migrate** command:\
`./manage.py lms migrate <app_name> --settings=devstack_docker`
 
## On production

`sudo -H -u edxapp bash`\
`source /edx/app/edxapp/edxapp_env`\
`cd ~/edx-platform`

Create your app migrations with **makemigrations** command :\
`./manage.py lms makemigrations <app_name> --settings=aws`

For example, if you modified a model from 'student' app :\
`./manage.py lms makemigrations student --settings=aws`

Once your migration have successfully been created, you need to run it with **migrate** command:\
`./manage.py lms migrate <app_name> --settings=aws`
 
