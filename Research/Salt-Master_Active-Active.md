# Study Active-Active Configuration For Salt-Master  
Source: EOS-9550

## Procedure  
1.  Intall salt-master on all nodes  
    ```
    yum install salt-master
    ```  
1.  Copy the keys from primary node located at `/etc/salt/pki` to non-primary nodes  
    ```
    [root@srvnode_2 ~]# scp -r /etc/salt/pki srvnode_2:/etc/salt/pki
    master.pub                                        100%  451     1.3MB/s   00:00
    master.pem                                        100% 1675     5.8MB/s   00:00
    ```  

1.  Restart salt-master on all nodes  
    ```
    systemctl restart salt-master
    ```  

1.  Install salt-minion on both nodes  
    ```
    yum install salt-minion
    ```  

1.  Configure master and related values in configuration file `/etc/salt/minion`  
    > master:  
    >    - srvnode_1  
    >    - srvnode_2  
    > 
    > master_type: str    
    > random_master: True  
    > master_shuffle: False  

1.  Restart salt-minion  
    ```
    systemctl restart salt-master
    ```

1.  Checked for key acceptance on both nodes
    **Node-1:**
    ```
    [root@srvnode_2 ~]# salt-key -L
    Accepted Keys:
    Denied Keys:
    Unaccepted Keys:
    srvnode_1
    srvnode_2
    Rejected Keys:

    [root@srvnode_2 ~]# salt-key -A -y
    The following keys are going to be accepted:
    Unaccepted Keys:
    srvnode_1
    srvnode_2
    Key for minion srvnode_1 accepted.
    Key for minion srvnode_2 accepted.

    [root@srvnode_2 ~]# salt "*" test.ping
    srvnode_1:
        True
    srvnode_2:
        True

    [root@srvnode_2 demo]# salt "*" grains.get master
    srvnode_1:
        srvnode_2
    srvnode_2:
        srvnode_2
    ```

    **Node-2:**
    ```
    [root@srvnode_1 ~]# salt-key -L
    Accepted Keys:
    Denied Keys:
    Unaccepted Keys:
    srvnode_1
    srvnode_2
    Rejected Keys:
    [root@srvnode_1 ~]# salt-key -A -y
    The following keys are going to be accepted:
    Unaccepted Keys:
    srvnode_1
    srvnode_2
    Key for minion srvnode_1 accepted.
    Key for minion srvnode_2 accepted.
    [root@srvnode_1 ~]# salt-key -L
    Accepted Keys:
    srvnode_1
    srvnode_2
    Denied Keys:
    Unaccepted Keys:
    Rejected Keys:
    [root@srvnode_1 ~]# salt "*" test.ping
    srvnode_1:
        True
    srvnode_2:
        True
    [root@srvnode_1 ~]# salt "*" grains.get master
    srvnode_1:
        srvnode_1
    srvnode_2:
        srvnode_1
    ```

## Observations

1.  On node-1, at times auto-detection of the keys doesn't list all keys after waiting for couple of mins and restarting services. Firing `salt-call state.highstate` command helps detection of the minions on node-1. ( needs Exploration.)
    This didn't happen on secondary node though. The keys were auto-detected by its master.

1.  Created a basic pillar file and a state file and verified it is accessible across both nodes.
    It was observed that, in a failover scenario the pillar files and srv(both srv & srv_user) are required in sync across all nodes.
