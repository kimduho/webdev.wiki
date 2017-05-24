* npm and gulp installations
  * source code installations
```sh
$ wget https://nodejs.org/dist/v6.10.3/node-v6.10.3-linux-x64.tar.xz
$ tar xvfJ node-v6.10.3-linux-x64.tar.xz
$ ...
```
* binary installations
```sh
$ sudo apt-get install node npm
$ mkdir -p ~/src/; cd ~/src/
$ sudo npm install gulp gulp-sass browser-sync gulp-useref gulp-uglify gulp-if gulp-cssnano gulp-imagemin gulp-cache del run-sequence gulp-newer
```
* uninstallation
```sh
$ sudo npm uninstall gulp-newer run-sequence del gulp-cache gulp-imagemin gulp-cssnano gulp-if gulp-uglify gulp-useref browser-sync gulp-sass gulp
```
* forcefully removing all installed node packages
  * first of all, move to the upper folder of node_modules/
```sh
$ ls node_modules/ | xargs | awk -F'^' '{ print "npm prune " $1 }' | sh
```
