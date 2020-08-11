1.  Install SaltStack:  
    $ `yum install -y salt-master salt-minion`  

1.  Copy Salt config files:  
```
$ cp /opt/seagate/eos-prvsnr/files/etc/salt/master /etc/salt/master
$ cp /opt/seagate/eos-prvsnr/files/etc/salt/minion /etc/salt/minion
```
1.  Setup minion_id  
    $ `vim /etc/salt/minion_id`  
    ***NOTE**: Minion id for first node is `srvnode-1`. For subsequent nodes it would be `srvnode-n`, where n is the node count.  
    E.g. srvnode-2 for second node and so on.*  

1.  Set salt-master fqdn in `/etc/salt/minion`  
    ```
    # Set the location of the salt master server. If the master server cannot be
    # resolved, then the minion will fail to start.
    master: srvnode-1                   # <== Change this value to match salt-master fqdn
    ```

1.  Restart Salt Minion:  
    $ `systemctl restart salt-minion`  
    $ `systemctl restart salt-master`
    
1.  Register node into salt-master  
    $ `salt-key -L`  
    $ `salt-key -A -y`  

1.  Rescan SAS HBA (For HW node with attached storage enclosure):  
    $ `yum install sg3_utils -y`  
    $ `rescan-scsi-bus.sh`