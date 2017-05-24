* start from virtual machine side
```sh
$ mkdir ~/src/test_django; cd ~/src/test_djagno;
$ virtualenv --python=/usr/bin/python3.5 env;
$ source env/bin/activate; # for pip environment activation
$ pip freeze;
$ deactivate; # for deactivation purpose
```
* next in local
```sh
$ mkdir ~/src/; cd ~/src/;
$ git clone https://<bitbucket_user_id>@bitbucket.org/<group_name>/test_django.git test_django;
```
* next in PyCharm
  * create new django project: Django --> (Location) /home/<user_id>/src/test_django/; (remote env) SSH Credentials --> Host / User name / Auth type (password) / Password / <password> / /home/<user_id>/src/test_django/env/bin/python; --> (Interpreter) 3.5.2 at ssh://<user_id>@<hostname>:...
  * Remote project location: /home/<user_id>/src/test_django
  * More Settings --> Disable Django admin
  * Create --> create a project from existing sources instead
