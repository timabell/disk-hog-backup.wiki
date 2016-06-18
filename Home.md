
    http://www.mikerubel.org/computers/rsync_snapshots/
    http://rsnapshot.org/
    rsync --link-dest hardlink to files in DIR when unchanged

# plan

golang

* first backup
    * copy everything from source to dest - watch out for changing files
    * spot dupes, hardlink them
* second backup
    * hard link to old backup if same
    * spot dupes, hardlink them
* when down to last xMb (default 100)
    * hardlink files till we hit an unseen thing to back up
      * find the least desirable backup, remove the whole thing in one go
      * continue if enough space else loop

