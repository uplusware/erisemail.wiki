_NOTE: Only support "Type 6" federation. Please refer to [XEP-0238: XMPP Protocol Flows for Inter-Domain Federation](https://xmpp.org/extensions/xep-0238.html)_
1. generate client certification and key for each XMPP server based on local CA.
    * Case 1: _The common name is the peer domain name._
    * Case 2: _The common names includes the peer domain name._
    * Case 3: _The common names match the peer domain name with wildcard._

2. Create a directory for each XMPP server in `/etc/erisemail/cert/client`.
    * _The directory's name is the domain name of each XMPP server._
    * eg.: `/etc/erisemail/cert/client/erisexmpp.com`

3. Copy the corresponding ca certification file, client certification file, key file and password file into the related directory
    