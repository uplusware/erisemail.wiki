* `sudo apt-get install gcc g++ make openjdk-8-jdk﻿​ unzip`
* Install and configure MariaDB and memcached and their development libraries.
* `sudo apt-get install mariadb-server libmariadb-client-lgpl-dev memcached libmemcached-dev`

* Enter the directory the source code of erisemail
* Download and build OpenSSL
   * Download openssl from http://openssl.org into the erisemail source code tree.
       * eg.: `wget https://www.openssl.org/source/openssl-1.0.2j.tar.gz`
   * Extract and rename or `ln -s` it to `openssl`,the default path is 'erisemail_path/openssl'.
   * `cd openssl`
   * `./config no-shared`
   * `make`
   * `make test`
* Download Hadoop if want HDFS based, the default path is 'erisemail_path/Hadoop'.
   * `cd src/`  
edit the path of OPenSSL, hadoop,jvm and mysql in the Makefile to your own server set.  
   * `vim Makefile`
* Build erisemail
   * `make` or `make HDFS=1` if want HDFS based.
* `cd ../script`  
*edit the file of erisemail-utf8.conf,set domain,the database config.
`vim erisemail-utf8.conf`
* Run `release.sh` to generate the installation files package
* Run `sudo intsall.sh` in installation package
* configure _/etc/erisemail/erisemail.conf_ 
 * Please refer README-EN.html or README-ZH.html or [Online Manual](https://github.com/uplusware/erisemail/wiki/Manual) in the installation package
* Run `sudo /etc/init.d/eriseutil --install` to intstall the server (make sure every step is successful.)
* Run `sudo /etc/init.d/erisemail start` to start the service  
edit hostname if necessary to your mail domain.
`vim /etc/hostname` or `#hostname mail_domain`
