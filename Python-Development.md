# Python Development
## prerequisites
```sh
# yum install zlib-devel bzip2 bzip2-devel readline-devel sqlite sqlite-devel openssl-devel
```

## virtualenv management
* installation
```sh
$ sudo apt-get install build-essential autoconf libtool python3 python3-pip python-dev python3-dev
$ sudo apt-get install python-virtualenv
$ pip install --upgrade pip virtualenv
```
* using virtualenv
```sh
$ virtualenv --python=/usr/bin/python3 ~/src/project/env
$ source ~/src/project/env/bin/activate
(env) $ pip install --upgrade pip
(env) $ pip freeze
$ deactivate
```

## pyenv management
* pyenv installation
 * more information: [here](https://github.com/yyuu/pyenv#readme)
```sh
$ whoami
kimduho
$ git clone git://github.com/yyuu/pyenv.git ~/.pyenv; // should install in each user's root path // (1) or
$ curl -L https://raw.githubusercontent.com/yyuu/pyenv-installer/master/bin/pyenv-installer | bash; // (2)
$ echo export PYENV_HOME=$HOME/.pyenv >> ~/.bashrc
$ echo export PATH=$PATH:$PYENV_HOME/bin >> ~/.bashrc
$ echo eval "$(pyenv init -)" >> ~/.bashrc
$ source ~/.bashrc
$ pyenv install 2.7.8
$ pyenv shell 2.7.8
$ pyenv versions
  system (set by /home/kimduho/.pyenv/version)
* 2.7.8
$ pyenv global 2.7.8
$ pyenv versions
$ pyenv rehash
```

## virtualenv management
* virtualenv installation
 * more information: [here](https://github.com/yyuu/pyenv-virtualenv)
```sh
$ git clone https://github.com/yyuu/pyenv-virtualenv.git ~/.pyenv/plugins/pyenv-virtualenv
$ echo eval "$(pyenv virtualenv-init -)" >> ~/.bashrc
$ source ~/.bashrc
```
* virtualenv usage
 * set "Test" project to virtualenv 2.7.8, install requirements of the project:
```sh
$ pyenv virtualenv 2.7.8 virtualenv-test-2.7.8
$ pyenv shell virtualenv-test-2.7.8
pyenv-virtualenv: activate virtualenv-test-2.7.8
(virtualenv-test-2.7.8) ~$ cd ~/Test; pip install -r Test/requirements.txt
(virtualenv-test-2.7.8) ~$ pip install http://www.cfilt.iitb.ac.in/biplab/practNLPTools-1.0.tar.gz
```
* activate and deactivate
```sh
$ pyenv activate virtualenv-test-2.7.8
$ pyenv deactivate
```
* delete virtual environment
```sh
$ pyenv uninstall virtualenv-test-2.7.8; // or
$ rm -r ~/.pyenv/versions/virtualenv-test-2.7.8/
```