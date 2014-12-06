For complete system backups, the backup user has to be root. Otherwise a bunch of files and directories will not be accessible 

## rsyncd

This is the account (and also module in my solution) to use in the rsync daemon. It is password protected to avoid a user deleting another user's backups

For this, a file readable only to the backup user should contain the password by itself. The client should invoke rsync with the –password-file flag

## SSH

To make the solution useful as an hourly backup, the connection has to be passwordless, but also if backing up over the internet or any unreliable network (i.e. any) ssh is recommended. 

### Setting passwordless login

First we need to create the key used to log in.
Replace CLIENT by a string that will let you recognize this key as coming from this computer and run it in the client computer. This is just a comment in the key but will allow you to remove a compromised key easily from the server. Make sure there's a .ssh directory in the backup client's home dir and run the commands as the backup client; otherwise the key will not work 

    ssh-keygen -f ~/.ssh/backupKey -C 'Backup key from <CLIENT>' -N '' -t rsa
 -N '' will make the passphrase empty, if the passphrase is empty, we will be prompted every time we use the key, thus making it not passwordless

Then copy the public key to the backup server by replacing remotebox with the host or ip of the backup server. Make sure .ssh is created and writable in the backup user's folder in server. If you have password access to the backup account (not recommended after setup is complete) run 

    ssh-copy-id -i ~/.ssh/backupKey.pub backup@remotebox
Otherwise copy the text from the **public** key to the backup user's ~/.ssh/authorized_keys file in a new line 

### Restricting authorized ssh key
To limit what the passwordless key can do, in the server go to the backup user home directory and edit the authorized key under ~/.ssh/authorized_keys and add this to the beginning of the key you want to limit
 
    command="/usr/local/bin/rrsync DIR" (rest of key after a space) ssh-rsa AAAB3Z.....
where DIR is the root of your snapshots hierarchy. i.e. 1 level above the clients' folders rrsync will limit the operations allowed. In my case that is /mnt/Backup/Snapshots
rrsync is shipped with rsync, it is usually compressed in a .gz file. After decompressing it, put it in /usr/local/bin and make sure the backup user has execute permission

Two things to notice:  
* daemon is disabled by default (it has a mapping of -1, change it to 0)
* delete should be disabled since we are always sync'ing to an empty directory and this switch could potentially be used to delete someone's backup 