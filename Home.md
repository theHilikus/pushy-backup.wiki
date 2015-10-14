This is a snapshot backup solution that allows for easy restoration of files.

It is similar to [rsnapshot](http://rsnapshot.org/) (which itself is based on [this article](http://www.mikerubel.org/computers/rsync_snapshots/)) except that it pushes data instead of pulling it. There is a hack available in the rsnapshot FAQ to allow push backups but I decided to create a new solution and cover security (transfer is done via SSH), which is not covered in the FAQ
