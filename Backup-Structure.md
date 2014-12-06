This is a sample of the backup structure as it will be in the server

* User1
    * Client1 (MySystem_linux)
      * group1 or level of backup (Important.Hourly)
      * group2 (Important.Daily)
      * group3 (Complete.Weekly)
      * group4 (Complete.Monthly)

In this case we are keeping frequent backups of important files and not so frequent backups for the rest of the system. Note that the backup filesets don't have to be the same across different groups. Space saving (i.e. hard-linking) will be done across the whole client


* Client2 (MySystem_windows)
  * group1 (Monthly)
* Client3 (Laptop)


Each user might have different clients (e.g linux system and windows system)
