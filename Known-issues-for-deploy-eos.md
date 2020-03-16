# Known issues  

## **Known Issue 1**:  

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

## **Known Issue 2**:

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

## **Known Issue 3**:

**Problem:**  
  s3 endpoints points to wrong ip in */etc/hosts*  
**Description**:  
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

## **Known Issue 4**:

**Problem:**  
  `pcs status` shows some services under *Failed Resource Action*  
**Description**:  
  After the cluster is deployed successfully and all the eos services are listed as 'started' a few services are listed uneder "Failed Resource Action"

**Solution:**  
  They are harmless for now and they will get removed as part of HA milestone 3 (M3).
