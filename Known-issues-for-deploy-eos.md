# Known EOS deployment issues

## Known Issue 1

**Problem:**  
  Minions timeout during deploy-eos execution & the deploy-eos command exits with error "Minion did not return. [No response]"

**Description:**  
  Some salt components (e.g. components.system) take longer time to execute during deploy-eos and the deploy-eos exits with following message:  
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
  This is a timing issue as default timeout set for salt commands to wait for minions was 5 minutes.
  Provisioner has made the changes to make it to 10 minutes, still on some systems (depending upon the configuration) if the minion is not able to apply the component within 10 minutes the above error is seen.

**Solution:**  
  The solution is to rerun the command again.

## Known Issue 2

**Problem:**  
   At the end of setup-provisioner, the command appears hung while updating the salt mines.  
   The command will hung like this:  
   ```
   INFO: Updating hostnames in cluster pillar
   INFO: Updating target build in release pillar
   INFO: Triggering salt data mining
   eosnode-1:
       True
   ```
**Solution:**
   Just terminate the command using ctrl+c to end it.
   Ensure that salt configuration is working fine:
   ```
   # salt '*' test.ping
   eosnode-1:
       True
   eosnode-2:
       True
   ```
   Should return True for both the nodes

## Known Issue 3

**Problem:**  
  s3 endpoints points to wrong ip in */etc/hosts*

**Description:**
  After cluster ip feature is added, the s3 endpoints (*s3.seagate sts.seagate.com iam.seagate.com 
  sts.cloud.seagate.com*) need to point to cluster ip on both the nodes but they point to data interface ip.  

**Solution:**  
 **Update */etc/hosts* file on both nodes** so that all s3 endpoints point to the cluster ip.  
 Run following command **on primary node** to get the cluster ip:  
 ```
 $ salt 'eosnode-1' pillar.item cluster:cluster_ip | tail -1
   172.19.222.27
 ```
 put this cluster ip in */etc/hosts* against s3 endpoints  
 ``` 
 $ cat /etc/hosts | grep s3
 172.19.222.27  s3.seagate.com sts.seagate.com iam.seagate.com   sts.cloud.seagate.com
 ``` 
**NOTE:** The above line will already be there in */etc/hosts* just update it with cluster ip.

## Known Issue 4

**Problem:**  
  `pcs status` shows some services under *Failed Resource Action*

**Description:**
  After the cluster is deployed successfully and all the eos services are listed as 'started' a few services are listed uneder "Failed Resource Action"

**Solution:**  
  They are harmless for now and they will get removed as part of HA milestone 3 (M3).

## Known Issue 5

**Problem:**  
 deploy-eos fails during provisioning of HA component.

**Description:**
  deploy-eos fails with following error:  
  ```
  ----------
  ID: start EES HA cluster
    Function: cmd.run
    Name: __slot__:salt:setup_conf.conf_cmd('/opt/seagate/eos/hare/conf/setup-ha.yaml', 'hare:init')
    Result: False
    Comment: Command "/opt/seagate/eos/hare/libexec/build-ees-ha /var/lib/hare/cluster.yaml /var/lib/
    hare/build-ees-ha-args.yaml" run
    Started: 06:16:07.483593
    Duration: 8516.062 ms
    Changes:   
              ----------
              pid:
                  57761
              retcode:
                  1
              stderr:
                  ERROR: the IP address on the sm10-r20.pun.seagate.com failed to be configured.
                  Check the networking configuration, make sure the netmask of
                  the main IP on enp175s0f1 interface is <= 24 bits.
              stdout:
                  Adding the roaming IP addresses into Pacemaker...
                  Warning: Validation for node existence in the cluster will be skipped
                  Warning: Validation for node existence in the cluster will be skipped
                  CIB updated
                  Adding LNet...
                  Adding lnet-clone ip-c1 (kind: Mandatory) (Options: first-action=start then-action=$tart)
                  Adding lnet-clone ip-c2 (kind: Mandatory) (Options: first-action=start then-action=start)
                  CIB updated
                  CIB updated
                  Preparing Hare configuration files...
  ```  
  This is a config issue and finding a root cause is in progress *(XXX Jira link?)*. 
  There is a workaround available:   

**Solution:**  
  Run following commands in the exact **same sequence from primary node**:  
  ```
  pcs cluster stop --all    # This takes time, if it takes forever then kill it and run next command
  pcs cluster destroy
  salt 'eosnode-2' state.apply components.ha.corosync-pacemaker
  salt 'eosnode-1' state.apply components.ha.corosync-pacemaker
  ```
  Run following commands **on both the nodes**  
  ```
  - find out the failed services.   
    systemctl list-units --state=failed
  - reset the failed services for all failed services listed in prev command:  
    systemctl reset-failed <failed - service >
  ```
  Rerun the ees_ha component again:  
  ```
  salt '*' state.apply components.ha.ees_ha
  ```

## Known Issue 6

**Problem:**  
 [EOS-6325](https://jts.seagate.com/browse/EOS-6325)  
 deploy-eos fails during provisioning of HA component.   

**Description:**
  deploy-eos fails with following error:  
  ```
  ----------
  ID: start EES HA cluster
    Function: cmd.run
    Name: __slot__:salt:setup_conf.conf_cmd('/opt/seagate/eos/hare/conf/setup-ha.yaml', 'hare:init')
    Result: False
    Comment: Command "/opt/seagate/eos/hare/libexec/build-ees-ha /var/lib/hare/cluster.yaml /var/lib/
    hare/build-ees-ha-args.yaml" run
    Started: 06:16:07.483593
    Duration: 8516.062 ms
    Changes:   
              ----------
              pid:
                  57761
              retcode:
                  1
              stderr:
                  ?[1;33mWarning?[0m: Could not locate a cache base directory from the environment.

                  You can provide a cache base directory by pointing the $XDG_CACHE_HOME
                  environment variable to a directory with read and write permissions.


                  ?[1;33mWarning?[0m: Could not locate a cache base directory from the environment.

                  You can provide a cache base directory by pointing the $XDG_CACHE_HOME
                  environment variable to a directory with read and write permissions.
                  
                  { Truncated output}

                  mount: special device /dev/disk/by-id/dm-name-mpathp2 does not exist
  ```  
  This is [known issue with multipath](https://access.redhat.com/solutions/227073) on Rehad based systems
  
**Solution:**  
  This will be fixed in Provisioning soon to forcefully detect the path of the multipath devices.  

  As a workaround please run following commands in the exact **same sequence from primary node**:  
  ```
  pcs cluster stop --all    # This takes time, it takes forever kill it and run next command
  pcs cluster destroy
  salt 'eosnode-2' state.apply components.ha.corosync-pacemaker
  salt 'eosnode-1' state.apply components.ha.corosync-pacemaker
  salt '*' state.apply components.ha.ees_ha.teardown  
  ```
  Run following commands on both the nodes  
  - unmount /var/mero if mounted  
      $ `umount /var/mero `  
  - find out the failed services.   
      $ `systemctl list-units --state=failed`  
  - reset the failed services for all failed services listed in prev command:  
    systemctl reset-failed <failed - service >  
  
  Rerun the ees_ha component again:  
  $ `salt '*' state.apply components.ha.ees_ha`  

  Run deploy-eos command to continue installing the rest of the components  
  $ `sh /opt/seagate/eos-prvsnr/cli/deploy-eos -v`  

## Known Issue 7

**Problem:**  
 after deploy-eos is run successfuly service haproxy remains in failed state.   

**Description:**
  [EOS-6369](https://jts.seagate.com/browse/EOS-6369)
  deploy-eos runs successfully but due to the issue mentioned above EOS-6369 the haproxy service remains in failed state.

**Solution:** 
  restart the haproxy service on both nodes using following command, run this on primary node:  
  $`salt '*' service.start haproxy`  

## Known Issue 8
[EOS-5922](https://jts.seagate.com/browse/EOS-5922) issue is a blocker for LCO lab nodes. `cluster_ip` parameter can't be set in cluster.sls.  
Please check status this issue before doing provisioning.


## Known Issue 9
Valid at least for LCO Lab nodes.  
It was found that enabled puppet agent causes `/etc/yum.repo.d` directory to be cleaned at arbitrary moment during deploy.    
It leads to deploy fail when some random package can't be installed due to missing dependencies - in fact - missing repos.  
Workaround:  
Call `systemctl stop puppet.service` once system is successfully loaded.  