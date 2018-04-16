NOTE: The Distributed Cluster depends on the replication function in MySQL/MariaDB

use `make DIST=1` to compile the code. And install it into every host of cluster.

Pick up one host as master and set `ClusterMaster = yes` and others set `ClusterMaster = no`

`sudo eriseutil --install`

Set mysql replciation in the slaves for the following tables:

`replicate-do-table=erisemail_db.usertbl`

`replicate-do-table=erisemail_db.leveltbl`

`replicate-do-table=erisemail_db.grouptbl`
