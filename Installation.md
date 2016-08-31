* Install and configure MariaDB and memcached and their development libraries.(Ubuntu)
 * `sudo apt-get install libssl-dev`
 * `sudo apt-get install openssl`
 * `sudo apt-get install mariadb-server`
 * `sudo apt-get install libmariadbclient-dev`
 * `sudo apt-get install memcached`
 * `sudo apt-get install libmemcached-dev`
 * Run `release.sh` to generate the installation files package
 * run `sudo intsall.sh` in installation package
* configure _/etc/erisemail/erisemail.conf_ 
 * Please refer README-EN.html or README-ZH.html in the installation package
* `sudo /etc/init.d/eriseutil --install`
* `sudo /etc/init.d/erisemail start`