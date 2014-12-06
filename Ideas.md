* Compress old (if they are hard links then this won't work “stat -c %h”)
* Block insistent clients for some time (i.e. smallest interval allowed by server)
* Only make backup valid if there were any changes 