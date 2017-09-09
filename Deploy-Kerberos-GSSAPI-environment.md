## Prepare environment
### KDC Server
```
sudo apt-get install krb5-admin-server
sudo apt-get install krb5-kdc

sudo /etc/init.d/krb5-admin-server restart
sudo /etc/init.d/krb5-kdc restart
```
### KDC Client (Mail server and Mail Client)
```
sudo apt-get install krb5-user
```
## Setup
### KDC Server
```
sudo vim /etc/krb5.conf
sudo vim /etc/krb5kdc/kdc.conf

sudo krb5_newrealm
sudo kdb5_util create ERISESOFT.COM -s

sudo /etc/init.d/krb5-admin-server restart
sudo /etc/init.d/krb5-kdc restart

sudo kadmin.local -q 'addprinc -randkey imap/mail.erisesoft.com@ERISESOFT.COM'
sudo kadmin.local -q 'addprinc -randkey pop/mail.erisesoft.com@ERISESOFT.COM'
sudo kadmin.local -q 'addprinc -randkey smtp/mail.erisesoft.com@ERISESOFT.COM'
sudo kadmin.local -q 'addprinc -randkey xmpp/mail.erisesoft.com@ERISESOFT.COM'

sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab imap/mail.erisesoft.com@ERISESOFT.COM'
sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab pop/mail.erisesoft.com@ERISESOFT.COM'
sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab smtp/mail.erisesoft.com@ERISESOFT.COM'

sudo kadmin.local -q 'addprinc test1@ERISESOFT.COM'
kadmin.local: ktadd -keytab /tmp/krb5-usr.keytab test1@ERISESOFT.COM

sudo scp /tmp/krb5-srv.keytab mail.erisesoft.com:/etc/krb5.keytab
sudo scp /tmp/krb5-usr.keytab <client>:/etc/krb5.keytab
```

### Mail Server
```
export KRB5_KTNAME=/etc/krb5.keytab
sudo vim /etc/krb5.conf

kinit -k imap/mail.erisesoft.com
kinit -k pop/mail.erisesoft.com
kinit -k smtp/mail.erisesoft.com
kinit -k xmpp/mail.erisesoft.com

klist -k -t /etc/krb5.keytab
```
### Mail Client
```
export KRB5_KTNAME=/etc/krb5.keytab
kinit -k test1
klist -k -t /etc/krb5.keytab
```
### Test
```
gsasl --connect mail.erisesoft.com:143 -a test1@erisesoft.com -d
gsasl --connect mail.erisesoft.com:25 -a test1@erisesoft.com -d
gsasl --connect mail.erisesoft.com:110 -a test1@erisesoft.com -d
```