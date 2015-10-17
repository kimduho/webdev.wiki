# Python Django Web Development
## Requirements and Setup
* Requirements
```sh
$ hostname; // check hostname
$ hostname -f; /// check hostname with fully qualified domain name (FQDN)
$ sudo yum install python mysql
$ sudo yum install httpd httpd-devel
$ rpm -qa | grep httpd
$ sudo updatedb; locate apxs
/usr/bin/apxs
/usr/share/man/man1/apxs.1.gz
$ sudo yum install mod_wsgi
$ python setup.py install; // install 'pip'
$ pip install mod_wsgi; // or
$ sudo yum install mod_wsgi-httpd; // basically, this is also possible
```
* Installation
```sh
$ pip install django
$ pip install django-admin-tools
```
* Checks
```sh
$ mod_wsgi-express start-server; // check if mod-wsgi is installed properly, or alternately
$ mod_wsgi-express start-server --port 8001; // change the port to 8001 instead of 8000
$ wget http://localhost:8000/
$ mod_wsgi-express setup-server wsgi.py --port=80 \
    --user www-data --group www-data \
    --server-root=/etc/mod_wsgi-express-80;
$ /etc/mod_wsgi-express-80/apachectl start
$ /etc/mod_wsgi-express-80/apachectl stop
$ /etc/mod_wsgi-express-80/apachectl restart
```
* Using mod_wsgi express with Django
```
INSTALLED_APPS = (
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'mod_wsgi.server',
)
```
```sh
$ python manage.py runmodwsgi
```
* django-admin-bootstrapped
```sh
$ pip install django-admin-bootstrapped;
```
 * add into INSTALLED_APPS **before** 'django.contrib.admin' as follows:
```
'django_admin_bootstrapped',
```
* Links
 * WSGI Module: [mod_wsgi](https://pypi.python.org/pypi/mod_wsgi)
 * [django-admin-bootstrapped](https://pypi.python.org/pypi/django-admin-bootstrapped)

## Basics
* django-admin
```sh
$ djang-admin
Type 'django-admin help <subcommand>' for help on a specific subcommand.

Available subcommands:

[django]
    check
    compilemessages
    createcachetable
    dbshell
    diffsettings
    dumpdata
    flush
    inspectdb
    loaddata
    makemessages
    makemigrations
    migrate
    runfcgi
    runserver
    shell
    showmigrations
    sql
    sqlall
    sqlclear
    sqlcustom
    sqldropindexes
    sqlflush
    sqlindexes
    sqlmigrate
    sqlsequencereset
    squashmigrations                                                                                                                                         
    startapp                                                                                                                                                 
    startproject
    syncdb
    test
    testserver
    validate
Note that only Django core commands are listed as settings are not properly configured (error: Requested setting INSTALLED_APPS, but settings are not configured. You must either define the environment variable DJANGO_SETTINGS_MODULE or call settings.configure() before accessing settings.).
```
