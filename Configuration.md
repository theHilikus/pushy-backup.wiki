The clients should run as root if we want to backup the complete system. The server however runs as a regular user (e.g. backup). To store all the permissions without being root in the server we need extended attributes in the filesystem where the backups are stored.  
For an ext3 partition, this can be accomplished by using user_xattr in the mount options in fstab

## Server
In the server there are two levels of configuration. One is when a new user is created to have clients; the other is when a new client for one of the current users is created to be backed up. Both need to be present

### Adding a new user

1. Add a new user in the rsync daemon user list (passwd) of the form `user:long_password`. The password can be created [here](http://www.pctools.com/guides/password/)
2. Create a directory in the hard drive for that user
3. Create a module in the rsync daemon for this user (rsyncd.conf) of the form  
```
[user]
comment = some comment
path = <path to dir created in the previous step>
auth users = <user created in step 1>
```
### Adding a new client
Since a single user can back up several computers, each computer needs its own client 

1. Create a directory inside the user's folder for the named client
2. Inside the client's directory create a configuration file for each group of backup planned. For example
```
levels=3 #number of levels in this type of backup

level0_count=16 #8 weeks @ 2/week
level0_promote_freq=30 #in days

level1_count=6
level1_promote_freq=60 #in days

level2_count=3
```
