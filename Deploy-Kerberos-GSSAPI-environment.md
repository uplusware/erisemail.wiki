## Example Environment(based on Ubuntu)
* KDC Server: kdc.demo.com
* Realm: DEMO.COM
* Mail Server: mail.demo.com
* Mail Client: 192.168.56.101

## Prepare 
### KDC Server
```
sudo apt-get install krb5-admin-server
sudo apt-get install krb5-kdc

sudo /etc/init.d/krb5-admin-server restart
sudo /etc/init.d/krb5-kdc restart
```
### KDC Client (Mail Server and Mail Client)
```
sudo apt-get install krb5-user
sudo apt-get install gsasl 
```
## Setup
### KDC Server
```
sudo vim /etc/krb5.conf
sudo vim /etc/krb5kdc/kdc.conf

sudo krb5_newrealm
sudo kdb5_util create DEMO.COM -s

sudo /etc/init.d/krb5-admin-server restart
sudo /etc/init.d/krb5-kdc restart

sudo kadmin.local -q 'addprinc -randkey imap/mail.demo.com@DEMO.COM'
sudo kadmin.local -q 'addprinc -randkey pop/mail.demo.com@DEMO.COM'
sudo kadmin.local -q 'addprinc -randkey smtp/mail.demo.com@DEMO.COM'
sudo kadmin.local -q 'addprinc -randkey xmpp/mail.demo.com@DEMO.COM'

sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab imap/mail.demo.com@DEMO.COM'
sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab pop/mail.demo.com@DEMO.COM'
sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab smtp/mail.demo.com@DEMO.COM'
sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab xmpp/mail.demo.com@DEMO.COM'

sudo kadmin.local -q 'addprinc test1@DEMO.COM'
sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-usr.keytab test1@DEMO.COM'

sudo scp /tmp/krb5-srv.keytab root@mail.demo.com:/etc/krb5.keytab
sudo scp /tmp/krb5-usr.keytab root@192.168.56.101:/etc/krb5.keytab
```

### Mail Server
```
export KRB5_KTNAME=/etc/krb5.keytab
sudo vim /etc/krb5.conf

kinit -k imap/mail.demo.com
kinit -k pop/mail.demo.com
kinit -k smtp/mail.demo.com
kinit -k xmpp/mail.demo.com

klist -k -t /etc/krb5.keytab
```
### Mail Client
```
export KRB5_KTNAME=/etc/krb5.keytab
kinit -k test1
klist -k -t /etc/krb5.keytab
```
### Test via gsasl in Client
```
gsasl --connect mail.demo.com:143 -a test1@demo.com -d
gsasl --connect mail.demo.com:25 -a test1@demo.com -d
gsasl --connect mail.demo.com:110 -a test1@demo.com -d
```