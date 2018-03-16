The following will guide through the basic setup of the scripts. If explicit commands or filenames are given they can differ if you use a distribution which is not based on Debian.  
1. [Automatic installation](#automatic-installation)
   1. [Manual steps after running the bootstrapper](#manual-steps-after-running-the-bootstrapper)
2. [Manual installation](#manual-installation)
   1. [Prerequisites](#prerequisites)
   1. [Installation layout](#installation-layout)
   1. [Useraccount dedicated to running lmp](#useraccount-dedicated-to-running-lmp)
   1. [Install the management script files](#install-the-management-script-files)
   1. [Secure the files](#secure-the-files)
   1. [Bash Completion](#bash-completion)
   1. [Install the mod](#install-the-mod)
   1. [Enable cron job for backups](#enable-cron-job-for-backups)
3. [Initial setup done](#initial-setup-done)


## Automatic installation
For a mostly automatic setup you can get the bootstrapper script and run it. This will do all the steps explained on this page in the section manual installation.
```
wget https://raw.githubusercontent.com/artnod78/KSP-DMP-Manager/master/bootstrapper/bootstrap.sh
chmod +x bootstrap.sh
./bootstrap.sh
```
### Manual steps after running the bootstrapper
If you want to use auto completion for the scripts (i.e. pressing \<TAB\> to complete the current parameter, \<TAB\>\<TAB\> to get a list of valid things in the current location) you have to enable Bash completion. Add (or uncomment if existing) the following line has to /root/.bashrc:  
``. /etc/bash_completion``

## Manual installation
### Prerequisites
Make sure all [[Prerequisites]] are installed.
### Installation layout
This guide will assume that the following paths will be used. You can use different ones but obviously you have to adapt some commands and settings.
 * **/home/ksp**: home for the user running the server and base path for the server management script system
 * **/home/ksp/backup**: by default backups of game data files will go here
 * **/usr/local/bin/lmm.sh**: Management script entry point
 * **/usr/local/lib/lmm/**: Base path of script components
 * **/etc/lmm.conf**: Global configuration options
 * **/etc/bash_completion.d/lmm**: Bash-completion configuration to auto-complete the commands for the scripts
 * **/etc/cron.d/lmm**: Cron job for game backups
 * **/etc/systemd/system/lmm.service**: SysD file to start/stop the instances on host boot/shutdown
### Useraccount dedicated to running lmp
As running the game as root is highly insecure create a new user just for the server.  
``useradd -d /home/ksp -m -r -s /bin/bash -U ksp``  
This will create a user and group named ksp (last parameter) with home directory /home/ksp. Both can be changed but you will also have to adapt the other steps later on.
### Install the management script files
1. Get the script files:  
``wget https://github.com/artnod78/KSP-DMP-Manager/archive/master.zip -O /tmp/LmpManager.zip``  

2. Extract the files to /:
```
TMPPATH=`mktemp -d`
unzip /tmp/LmpManager.zip -d $TMPPATH
cp -R $TMPPATH/KSP-DMP-Manager-master/scripts/* /
``` 
3. Open the file /etc/lmm.conf in the editor of your choice and edit the values. All values can be kept at their default if you did stick to the paths and names given in this tutorial. If you are not running a Debian based distribution make sure the paths for the commands defined at the end are correct.  

4. Make the server start at system boot:  
``systemctl enable lmm.service``
### Secure the files
Make the global config file lmm.conf only accessible to the root user:
```
chown root.root /etc/lmm.conf
chmod 0600 /etc/lmm.conf
```  

Files in the ksp-user folder owned by ksp:  
``chown ksp.ksp /home/ksp -R`` 

Also make all other scripts only writable by root:
```  
chown ksp.ksp /etc/init.d/lmm.sh
chown ksp.ksp /etc/bash_completion.d/lmm
chown ksp.ksp /usr/local/bin/lmm.sh
chown ksp.ksp /usr/local/lib/lmm -R
chmod 0777 /etc/systemd/system/lmm.service
chmod 0755 /etc/bash_completion.d/lmm
chmod 0755 /usr/local/bin/lmm.sh
chmod 0755 /usr/local/lib/lmm -R
```  
### Bash Completion
If you want to use auto completion for the scripts (i.e. pressing \<TAB\> to complete the current parameter, \<TAB\>\<TAB\> to get a list of valid things in the current location) you have to enable Bash completion. Add (or uncomment if existing) the following line has to /root/.bashrc:  
``. /etc/bash_completion``  

### Install the mod
Run ``lmm.sh updateengine``. To test the auto completion (if enabled) enter lmm.sh and press \<TAB\> twice. It should show you the allowed commands. Enter an additional up and press \<TAB\> once again and it should complete to ``updateengine``.  
This command will download and install LMPServer to the ``LMM_BASE`` and afterwards run first run itself. You can later on always run this command again to update the LMPServer files if there is an update on Github.

### Enable cron job for backups
If you want the system to automatically backup the instance configurations and game saves edit the file /etc/cron.d/lmm:  
``0 *     * * *   root    nice -n 15 /usr/local/bin/lmm.sh backup``  
(i.e. remove the hash character # from the start of the line).

First two columns specify on which minute (0) and which hour (* = every hour) the backup will be run. Next three specify day, month and day of week (you probably want to keep * here).

## Initial setup done
You can now continue with [[Instance management]]...