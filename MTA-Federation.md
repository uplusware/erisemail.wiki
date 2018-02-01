1. generate client certification and key for each MTA server based on local CA.
    * Case 1: _The common name is the peer MX domain name._
    * Case 2: _The common names includes the peer MX domain name._
    * Case 3: _The common names match the peer MX domain name with wildcard._

2. Create a directory for each MTA server in `/etc/erisemail/cert/client`.
    * _The directory's name is the MX domain name of each MTA server._
    * eg.: `/etc/erisemail/cert/client/erisemta.com`

3. Copy the corresponding ca certification file, client certification file, key file and password file into the related directory
    