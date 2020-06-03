[[_TOC_]]

# Software Update
>**NOTE**:
Software update refers to just yum package update and doesn't consider or is supposed to affect any software configurations. If there are any configuration changes or schema changes it qualifies as Software Upgrade and not Software Update

# Software Rollback
>**NOTE**:
Rollback is designed to be only reverting the packages changes effected by rpm update using *YUM rollback* capabilities.  


Please find below the steps that might be used to rollback the cluster to the state before sw update was triggered.

## Steps to Software Rollback
>**Note** (*All commands are to be run on primary node*)  
Before the update please explore last yum transaction ids for each node and **remember** (later it would be also possible but will require more exploration of the yum history):  
  `salt '*' cmd.run "yum history | grep ID -A 5"`  

1.  Turn on maintenence mode:
  $ `hctl node [--verbose] maintenance --all --timeout-sec=600`

1.  Do yum rollback to stored ids  
  `salt <node1> cmd.run "yum history rollback <ID>"`  

1.  Apply salt-master possibly changed configuration  
    `salt-run salt.cmd state.apply components.provisioner.salt_master.config`  
    Check that salt-master is running and all minions are connected  
    *Salt-master might be restarted during the previous step, so minions need time to reconnect to check list of connected minions*  
    `salt-run manage.up`  

1. Apply salt-minions possibly changed configuration  
    `salt '*' state.apply components.provisioner.salt_minion.config`  
    salt-minions might be restarted during that, so check they are re-connected  
    `salt-run manage.up`  

1. Turn off maintenence mode  
  `hctl node [--verbose] unmaintenance --all --timeout-sec=600`