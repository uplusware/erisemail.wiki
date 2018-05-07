* `sudo apt update`  
* `sudo apt upgrade` 
  
* Install and configure MariaDB and memcached and their development libraries.
* `sudo apt-get install mariadb-server libmariadb-client-lgpl-dev memcached libmemcached-dev`  
* enter mariadb, update password of root and add erisemail database ：  
`#mysql`  
`>use mysql; `  
`>update user set password=PASSWORD('your password') where user='root'; `   
`>CREATE DATABASE IF NOT EXISTS erisemail_db DEFAULT CHARSET utf8 COLLATE utf8_general_ci; `   
`>exit； `  
   
** Install by binary **  
download install package http://uplusware.org/.  
run `tar -xzf erisemail_***.gz`  
run `cd erisemail_filename`  
* edit the file of erisemail-utf8.conf. set domain, database.  
`vim erisemail.conf`  
install erisemail:   
`sudo eriseutil --install`  
`bash install.sh`  
start or stop  
*Run`/usr/bin/erisemaild start`  
*Run`/usr/bin/erisemaild stop`   
   
** Install by source code **  
* `sudo apt-get install gcc g++ make openjdk-8-jdk unzip`
* Enter the directory the source code of erisemail
* Download and build OpenSSL
   * Download openssl from https://www.openssl.org/source/ into the erisemail source code tree.
       * eg.: `wget https://www.openssl.org/source/openssl-1.0.2j.tar.gz`
   * Extract and rename or `ln -s` it to `openssl`,the default path is 'erisemail_path/openssl'.
   * `cd openssl`
   * `./config no-shared`
   * `make`
   * `make test`
* Download Hadoop http://hadoop.apache.org/releases.html if want HDFS based, the default path is 'erisemail_path/Hadoop'.
   * `cd src/`  
edit the dir of OPENSSL_DIR, HADOOP_DIR, LIBJVM_DIR and mariadb in the Makefile to your own set.  
   * `vim Makefile`  
   eg. LIBJVM_DIR= /usr/lib/jvm/java-8-openjdk-amd64/jre/lib/amd64/server/  
       -I/usr/include/mariadb/  
* Build erisemail
   * `make` or `make HDFS=1` if want HDFS based.
* `cd ../script`  
* edit the file of erisemail-utf8.conf. set domain, database.  
`vim erisemail-utf8.conf`    
`cd ../`  
* Run `bash build_release_install.sh` in installation package  
* Run `/usr/bin/eriseutil --install`  
start or stop erisemail:   
* Run`/usr/bin/erisemaild start`  
* Run`/usr/bin/erisemaild stop`  
 * Please refer README-EN.html or README-ZH.html or [Online Manual](https://github.com/uplusware/erisemail/wiki/Manual) in the installation package  

* edit hostname to your mail domain.  
`vim /etc/hostname` or `#hostname mail_domain` 
can resolve the error 'Helo command rejected: need fully-qualified hostname';