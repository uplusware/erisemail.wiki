## Example Environment(based on Ubuntu)
* KDC Server: kdc.example.com
* Realm: EXAMPLE.COM
* Mail Server: mail.example.com
* Mail Client: 192.168.56.101

## Prepare 
### KDC Server
```
sudo apt-get install krb5-admin-server
sudo apt-get install krb5-kdc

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
sudo kdb5_util create EXAMPLE.COM -s

sudo /etc/init.d/krb5-admin-server restart
sudo /etc/init.d/krb5-kdc restart

sudo kadmin.local -q 'addprinc -randkey imap/mail.example.com@EXAMPLE.COM'
sudo kadmin.local -q 'addprinc -randkey pop/mail.example.com@EXAMPLE.COM'
sudo kadmin.local -q 'addprinc -randkey smtp/mail.example.com@EXAMPLE.COM'
sudo kadmin.local -q 'addprinc -randkey xmpp/mail.example.com@EXAMPLE.COM'

sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab imap/mail.example.com@EXAMPLE.COM'
sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab pop/mail.example.com@EXAMPLE.COM'
sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab smtp/mail.example.com@EXAMPLE.COM'
sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-srv.keytab xmpp/mail.example.com@EXAMPLE.COM'

sudo kadmin.local -q 'addprinc test1@EXAMPLE.COM'
sudo kadmin.local -q 'ktadd -keytab /tmp/krb5-usr.keytab test1@EXAMPLE.COM'

sudo scp /tmp/krb5-srv.keytab root@mail.example.com:/etc/krb5.keytab

```

### Mail Server
```
export KRB5_KTNAME=/etc/krb5.keytab
sudo vim /etc/krb5.conf

kinit -k imap/mail.example.com
kinit -k pop/mail.example.com
kinit -k smtp/mail.example.com
kinit -k xmpp/mail.example.com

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
gsasl --connect mail.example.com:143 -a test1@example.com -d
gsasl --connect mail.example.com:25 -a test1@example.com -d
gsasl --connect mail.example.com:110 -a test1@example.com -d
```