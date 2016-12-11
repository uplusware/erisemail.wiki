# On Ubuntu 16.04.1
* Install and configure MariaDB and memcached and their development libraries.
 * `sudo apt-get install mariadb-server`
 * `sudo apt-get install libmariadb-client-lgpl-dev`
 * `sudo apt-get install memcached`
 * `sudo apt-get install libmemcached-dev`
 * Enter the directory the source code of erisemail
 * Downlload and build OpenSSL
    * Download openssl from http://openssl.org into the erisemail source code tree.
        * eg.: `wget https://www.openssl.org/source/openssl-1.0.2j.tar.gz` or `wget https://www.openssl.org/source/openssl-1.1.0c.tar.gz`
    * Rename or `ln -s` it to openssl-1.0.x or openssl-1.1.x up to its version.
    * `cd openssl-1.0.x` or `cd openssl-1.1.x`
    * `./config`
    * `make`
    * `make test`
 * Build erisemail
    * `cd src/`
    * `make` or `make openssl_v_1_1=1`
 * Run `release.sh` to generate the installation files package
 * Run `sudo intsall.sh` in installation package
* configure _/etc/erisemail/erisemail.conf_ 
 * Please refer README-EN.html or README-ZH.html in the installation package
* Run `sudo /etc/init.d/eriseutil --install` to intstall the server
* Run `sudo /etc/init.d/erisemail start` to start the service