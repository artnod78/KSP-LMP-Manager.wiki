In order to be able to use these scripts a few external dependencies have to be met. Most of them should already be installed on any Linux distribution.

Order of the list is from what you probably have to install yourself to what probably is installed anyway:
  * **xmlstarlet**: used to manipulate Settings.txt
  * **mono**: used to run Server.exe 
  * **screen**: used to run mono in a separate screen
  * **unzip**: used to unzip *.zip ;)

----
Everything below should be installed already:
  * **wget**, **curl**: downloads mod and scripts
  * **rsync**: create incremental backups of game data
  * **netstat**: showing the open ports
  * **Bash**: the whole thing heavily relies on features of Bash
  * **Init system**: for automatic start of lmp on server boot (Script designed for SysVInit, it should also work with systemd)
  * **awk**, **cut**, **tr**, **tail**: stream manipulation
  * **grep**, **sed**, **date**, **mkdir**, **touch**, **nc**: tools really every Linux distro should ship anyway ;)

## Ubuntu/Debian
If you're not root, or under a superuser, make sure to preface the aptitude commands with "sudo".  
``apt-get install curl xmlstarlet rsync net-tools unzip screen mono-complete``

## Others
Not tested by me. ;)