1.  Install SaltStack:  
    $ `yum install -y salt-master salt-minion`  

2.  Copy Salt config files:  
```
$ cp /opt/seagate/cortx/provisioner/srv/components/provisioner/salt_master/files/master /etc/salt/master
$ cp /opt/seagate/cortx/provisioner/srv/components/provisioner/salt_minion/files/minion /etc/salt/minion
```
3.  Setup minion_id  
    $ `vim /etc/salt/minion_id`  
    ***NOTE**: Minion id for first node is `srvnode-1`. For subsequent nodes it would be `srvnode-n`, where n is the node count.  
    E.g. srvnode-2 for second node and so on.*  

4.  Set salt-master fqdn in `/etc/salt/minion`  
    ```
    # Set the location of the salt master server. If the master server cannot be
    # resolved, then the minion will fail to start.
    master: srvnode-1                   # <== Change this value to match salt-master fqdn
    ```

5.  Restart Salt Minion:  
    $ `systemctl restart salt-minion`  
    $ `systemctl restart salt-master`
    
6.  Register node into salt-master  
    $ `salt-key -L`  
    $ `salt-key -A -y`  

7.  Rescan SAS HBA (For HW node with attached storage enclosure):  
    $ `yum install sg3_utils -y`  
    $ `rescan-scsi-bus.sh`