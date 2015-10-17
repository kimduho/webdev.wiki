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
* hello django project
```sh
$ django-admin.py startproject MyApp; // create a new <MyApp> project
$ cd ./myapp; tree;
.
├── db.sqlite3; // default database (MySQL / SQLite 3 / PostgreSQL) settings
├── manage.py; // main program
└── myapp
    ├── __init__.py; // treat the directory as a package (or a group of modules)
    ├── settings.py; // Settings/configuration
    ├── urls.py; // django website urls
    └── wsgi.py

1 directory, 5 files
$ python manage.py migrate; // database creation or synchronization
$ python manage.py runserver; // or start django web server with the port 8080
$ python manage.py runserver 8090; // or start with the specific port 8090
$ python manage.py runserver 0.0.0.0:8090;
$ wget http://localhost:8090/;
```
* simple view test
```sh
$ vi ./myapp/views.py;
from django.http import HttpResponse
import datetime

def test(request):
    return HttpResponse('Hello, Duho!')

def current_datetime(request):
    now = datetime.datetime.now()
    html = "<html><body>Current time is %s.</body></html>" % now
    return HttpResponse(html)

def hours_plus(request, offset):
    offset = int(offset)
    dt = datetime.datetime.now() + datetime.timedelta(hours=offset)
    html = "<html><body>In %s hour(s), it will be %s.</body></html>" %(offset, dt)
    return HttpResponse(html)
$ vi ./myapp/urls.py;
urlpatterns = [
    url(r'^test/$', 'myapp.views.test', name='test'),
    url(r'^time/$', 'myapp.views.current_datetime', name='time'),
    url(r'^time/hoursplus/(\d+)/$', 'myapp.views.hours_plus', name='time'),
]
$ python ./manage.py runserver 8090;
$ wget http://localhost:8090/test/;
$ wget http://localhost:8090/time/;
$ wget http://localhost:8090/hoursplus/10/;
```
