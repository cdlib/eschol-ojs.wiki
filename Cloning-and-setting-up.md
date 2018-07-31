Here's a procedure for setting up an instance of this code:

* git clone git@github.com:cdlib/eschol-ojs.git ojs
(if this doesn't work, try "git clone https://github.com/cdlib/eschol-ojs.git ojs")
* cd ojs
* vi .git/config

> [submodule "lib/pkp"]

>         url = git@github.com:cdlib/eschol-pkp-lib.git

* git submodule init
* git submodule update
* cd lib/pkp
* git checkout eschol_prod
* cd ../..``