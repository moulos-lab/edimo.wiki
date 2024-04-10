# Setup MongoDB

The platform and the annotation system will have MongoDB as the backend storage system. This section describes installation and customization of MongoDB in the backend server. We mostly follow the [official](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/) instructions.

## Number of open files and processes

MongoDB requires a minimum number of allowed opened files and processes to guarantee good functionality. These are either controlled temporarily by the `ulimit` command or permanently by modifying the `/etc/security/limits.conf` file.

To work with the installation, the following is enough:

```
ulimit -n 65536
```

To make the required changes permanent, enter (as root) the following lines in `/etc/security/limits.conf` (before `# End of file`):

```
* soft nofile 65536
* hard nofile 65536
* soft memlock unlimited
* hard memlock unlimited
```

## MongoDB installation

We then follow steps 1-4 [here](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/).
After completion and prior to starting the MonfoDB service, we need to configure where the MongoDB files will be stored. As the expected data will be of great volumes, we must ensure that they will live in a filesystem with sufficient space. In the following, it is assumed as `$HOME` (e.g. `$HOME=/media/big_storage/mongodb`.

### mongod config files

The data storage model we follow consists of two instances:

* An instance to hold main application data (user data, analyses, VCF file contents, annotations etc.)
* An instance to store the background annotation knowledge gathered from public resources

For the first instance (user data) the file will be stored in `/etc/mongod_userdb.conf` and contain the following:

```
# mongod_userdb.conf

# for documentation of all options, see:
#   http://docs.mongodb.org/manual/reference/configuration-options/

# Where and how to store data.
storage:
  dbPath: /media/database/userdb
  journal:
    enabled: true
#  engine:
#  mmapv1:
#  wiredTiger:

# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

# network interfaces
net:
  port: 27017
  bindIp: 127.0.0.1,10.0.2.15,192.168.56.102


# how the process runs
#processManagement:
#  timeZoneInfo: /usr/share/zoneinfo

security:
  authorization: enabled

#operationProfiling:

#replication:

#sharding:

## Enterprise-Only Options:

#auditLog:

#snmp:

```

For the second instance (background data) the file will be stored in `/etc/mongod_backdb.conf` and contain the following:

```
# mongod_userdb.conf

# for documentation of all options, see:
#   http://docs.mongodb.org/manual/reference/configuration-options/

# Where and how to store data.
storage:
  dbPath: /media/database/userdb
  journal:
    enabled: true
#  engine:
#  mmapv1:
#  wiredTiger:

# where to write logging data.
systemLog:
  destination: file
  logAppend: true
  path: /var/log/mongodb/mongod.log

# network interfaces
net:
  port: 27017
  bindIp: 127.0.0.1,10.0.2.15,192.168.56.102


# how the process runs
#processManagement:
#  timeZoneInfo: /usr/share/zoneinfo

security:
  authorization: enabled

#operationProfiling:

#replication:

#sharding:

## Enterprise-Only Options:

#auditLog:

#snmp:

```

