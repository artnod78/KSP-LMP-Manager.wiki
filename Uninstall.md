This page will describe how you can completely remove the stuff installed when you followed the install guide or used the bootstrapper.

## Removing files
First of all you obviously have to delete all files. These are:
```
/etc/lmm.conf
/etc/bash_completion.d/lmm
/etc/cron.d/lmm
/etc/init.d/lmm.sh
/home/ksp/
/usr/local/bin/lmm.sh
/usr/local/lib/lmm/
```  

Do not forget to make a copy of the save game if you want to keep it.

## Remove user
We created a user and group ksp, so remove it:
```
userdel ksp
groupdel ksp
```

Done.