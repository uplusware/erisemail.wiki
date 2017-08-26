1. generate client certification and key for each XMPP server based on local CA.

    * _The common name MUST be the peer domain name._

2. Create a directory for each XMPP server in `/etc/erisemail/cert/client`.
    * _The directory's name is the domain name of each XMPP server._

3. Copy the corresponding ca certification file, client certification file, key file and password file into the related directory
    * eg.: `/etc/erisemail/cert/client/erisexmpp.om`