# On Ubuntu 16.04.1
* Install and configure MariaDB and memcached and their development libraries.
 * `sudo apt-get install libssl-dev`
 * `sudo apt-get install openssl`
 * `sudo apt-get install mariadb-server`
 * `sudo apt-get install libmariadb-client-lgpl-dev`
 * `sudo apt-get install memcached`
 * `sudo apt-get install libmemcached-dev`
 * Run `release.sh` to generate the installation files package
 * Run `sudo intsall.sh` in installation package
* configure _/etc/erisemail/erisemail.conf_ 
 * Please refer README-EN.html or README-ZH.html in the installation package
* Run `sudo /etc/init.d/eriseutil --install` to intstall the server
* Run `sudo /etc/init.d/erisemail start` to start the service