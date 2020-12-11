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

**Make sure** your migration have **successfully** been created, then run it with **migrate** command:\
`./manage.py lms migrate <app_name> --settings=devstack_docker`

If your migration has been successfully run, you should get a similar log:

_Operations to perform:_\
_Apply all migrations: <app_name>_\
_Running migrations:_\
_Applying <app_name>.<migration_name>... **OK**_
 
## On production

`sudo -H -u edxapp bash`\
`source /edx/app/edxapp/edxapp_env`\
`cd ~/edx-platform`

Create your app migrations with **makemigrations** command :\
`./manage.py lms makemigrations <app_name> --settings=production`

For example, if you modified a model from 'student' app :\
`./manage.py lms makemigrations student --settings=production`

**Make sure** your migration have **successfully** been created, then run it with **migrate** command:\
`./manage.py lms migrate <app_name> --settings=production`

If your migration has been successfully run, you should get a similar log:

_Operations to perform:_\
_Apply all migrations: <app_name>_\
_Running migrations:_\
_Applying <app_name>.<migration_name>... **OK**_



 
