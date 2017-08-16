### kdc:
`sudo apt-get install krb5-admin-server`

`sudo apt-get install krb5-kdc`

`sudo vim /etc/krb5.conf`

`sudo vim /etc/krb5kdc/kdc.conf`

`sudo kdb5_util create EXAMPLE.COM -s`

`sudo /etc/init.d/krb5-admin-server restart`

`sudo /etc/init.d/krb5-kdc restart`

`sudo kadmin.local`

`kadmin.local: addprinc -randkey imap/mail.example.com@EXAMPLE.COM`

`kadmin.local: addprinc -randkey pop/mail.example.com@EXAMPLE.COM`

`kadmin.local: addprinc -randkey smtp/mail.example.com@EXAMPLE.COM`

`kadmin.local: ktadd -keytab /tmp/krb5-srv.keytab imap/mail.example.com@EXAMPLE.COM`

`kadmin.local: ktadd -keytab /tmp/krb5-srv.keytab pop/mail.example.com@EXAMPLE.COM`

`kadmin.local: ktadd -keytab /tmp/krb5-srv.keytab smtp/mail.example.com@EXAMPLE.COM`

`kadmin.local: addprinc user1@EXAMPLE.COM`

`kadmin.local: ktadd -keytab /tmp/krb5-usr.keytab user1@EXAMPLE.COM`

`sudo scp /tmp/krb5-srv.keytab mail.example.com:/etc/krb5.keytab`

`sudo scp /tmp/krb5-usr.keytab <client>:/etc/krb5.keytab`

### mail server:
`export KRB5_KTNAME=/etc/krb5.keytab`

`sudo apt-get install krb5-user`

`sudo vim /etc/krb5.conf`

`kinit -k imap/mail.example.com`

`kinit -k pop/mail.example.com`

`kinit -k smtp/mail.example.com`

`kinit -k xmpp/mail.example.com`

`klist -k -t /etc/krb5.keytab`

### client:
`export KRB5_KTNAME=/etc/krb5.keytab`

`sudo apt-get install krb5-user`

`kinit -k user1`

`klist -k -t /etc/krb5.keytab`

### test:
`gsasl --connect mail.example.com:143 -a user1@example.com -d`

`gsasl --connect mail.example.com:25 -a user1@example.com -d`

`gsasl --connect mail.example.com:110 -a user1@example.com -d`