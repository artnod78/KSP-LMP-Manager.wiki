With the instance management you can create a new server instance, edit existing instances or delete them. You can also list all defined instances and show the status of a single instance.

**Table of contents**
1. [Creating](#creating)
1. [Printing configuration](#printing-configuration)
1. [Editing](#editing)
1. [Deleting](#deleting)
1. [Listing](#listing)
1. [Start/Stop](#startstop)
1. [Status](#status)

## Creating
To create a new instance enter the following command:  
``lmm.sh instances create``  

This will first ask for a name for the new instance and afterwards ask you for all the config-parameters. Parameter queries look like this:
```
Server name [Luna Server]:
Base UDP port (1024-65533) [8800]:
Server description [Luna Server Description]:
...
 ```  
When you are done with entering all parameters the Settings.xml will be saved and the instance is ready to be started.
## Printing configuration
To view the current configuration settings use:  
``lmm.sh instances print_config <instancename>``

## Editing
To edit the configuration settings of an instance:  
``lmm.sh instances edit <instancename>``  

You will then be shown an interface to edit the options similar to the interface when creating a new instance.

## Deleting
To delete an instance enter:  
``lmm.sh instances delete <instancename>``  

You will then be asked to enter a confirmation code so you do not accidentally delete an instance.  
**WARNING**: This will delete every aspect of the instance

## Listing
To list all defined instances use:  
``lmm.sh instances list``  

This will output a list like in the following example:
```
Instance name        | Running  | Port | Version
---------------------+----------+------+---------
test1                |      yes | 8801 | 0.3.28
test2                |       no | 8802 | 0.3.28
my_first_instance    |      yes | 8803 | 0.2.22
```

## Start/Stop
Starting and stopping instances can be done through the following two commands:  
```
lmm.sh start <instancename>
lmm.sh kill <instancename>
```

## Status
To get a more detailed information about an instance use the following command:  
``lmm.sh status <instancename>``  

For a running instance the output will look like this:
```
Instance: toto

Status: Running
Open ports:
    8803 (udp)

Game info:
    Server name:    Linux Multi Universe #1
    Max players:    4
    Game Mode:      Sandbox

Network info:
    Port:           8803
    Public:         true

```  

If the instance is not running it will look like this:
```
Instance: toto

Status: NOT running

Game info:
    Server name:    Linux Multi Universe #1
    Max players:    4
    Game Mode:      Sandbox

Network info:
    Port:           8803
    Public:         true
```