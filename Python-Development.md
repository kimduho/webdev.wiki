# Python Development

## pyenv management
* pyenv installation
```sh
$ whoami
kimduho
$ git clone git://github.com/yyuu/pyenv.git ~/.pyenv; // should install in each user's root path
$ echo export PYENV_HOME=$HOME/.pyenv >> ~/.bashrc
$ echo export PATH=$PATH:$PYENV_HOME/bin >> ~/.bashrc
$ echo eval "$(pyenv init -)" >> ~/.bashrc
$ source ~/.bashrc
$ pyenv install 2.7.6
$ pyenv versions
* system (set by /home/kimduho/.pyenv/version)
  2.7.6
$ pyenv shell 2.7.6
$ pyenv global 2.7.6
$ pyenv versions
$ pyenv rehash
```
