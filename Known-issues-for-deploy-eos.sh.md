# Known issues  
 ** During deploy-eos.sh execution, after lustre installation nodes get rebooted. Please rerun above command again for remaining component installation.**


    **NOTE**: (EOS-5834/EOS-5836)
    
    Sometimes after reboot, host goes into maintenance mode. 
    To resolve this,  
    1. Login to host in maintenance mode and comment /var/mero and swap entries and reboot again. 
    2. Once host is up, uncomment /var/mero/ and swap entries on both the nodes and rerun the deploy-eos.sh on primary node.



**Known Issue 1**:  
```
[root@sm26-r19 ~]# sh /opt/seagate/eos-prvsnr/cli/deploy-eos
INFO: Updating salt pillar data
eosnode-1:
    True
eosnode-2:
    True
INFO: Applying 'components.system' for both nodes
eosnode-1:
    Minion did not return. [No response]
eosnode-2:
    Minion did not return. [No response]
ERROR: Minions returned with non-zero exit code
[root@sm26-r19 ~]#
``` 
1. Check the corosync-pacemake cluster status using command:
     `$ pcs cluster status`  
1. Check eos cluster status using command:
     `$pcs status`  


