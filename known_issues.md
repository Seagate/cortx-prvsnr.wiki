# Known issues

## Known Issue 1

**Problem:**  
  Firmware bundle upload and update functionality not working

**Symptoms and causes:**  
  * Failed to fetch update status.
  * Failed to upload firmware bundle file.
  * Failed to update the firmware

**Solution:**  
  1. Failed to fetch update status.
     1. Wait for 30 seconds, and then refresh the CORTX Manager. 
  2. Failed to upload firmware bundle file
     1. File format is incorrect. Upload the .bin file only
     1. File size is too large. The maximum allowed size is 2 GB.
     1. Check permission for /tmp/csm folder. This folder should be owned by user “csm”
  3. Failed to update the firmware
     Failure reason as per return by provisioner component. Check the csm_agent and provisioner logs.


## Known Issue 2

**Problem:**  
  Software package upload and update not working

**Symptoms and causes:**  
  * Failed to fetch update status.
  * Failed to upload firmware bundle file.
  * Failed to update the firmware

**Solution:**  
  1. Failed to fetch update status.
     1. Wait for 30 seconds, and then refresh the CORTX Manager. 
  2. Failed to upload firmware bundle file
     1. File format is incorrect. Upload .iso file only
     1. File size is too large. The maximum allowed size is 2 GB.
     1. Check permission for /tmp/csm folder. This folder should be owned by user “csm”
  3. Failed to update the firmware
     Failure reason as per return by provisioner component. Check the csm_agent and provisioner logs.


## Known Issue 3

**Problem:**  
  CORTX Manager is not working

**Symptoms and causes:**  
  * URL is incorrect.
  * csm_web service is not running.
    ```pcs resource show | grep csm-web```

**Solution:**  
  1. URL is incorrect. 
     Enter correct Mgmt_Vip, port and uri 
  2. csm_web service is not running  
     If not in active state, run the below command   
     `pcs resource enable csm-web`
  4. If problem is not solved  
     `pcs resource cleanup csm-web`


## Known Issue 4

**Problem:**  
  Capacity Dial showing to Total Space as 0.0 KB

**Symptoms and causes:**  
  * Storage details in capacity widget are incorrect

**Solution:**  
  * Wait 30 seconds, and then refresh the CORTX Manager.


## Known Issue 5

**Problem:**  
  Login failed on CORTX Manager

**Symptoms and causes:**  
  * Consul service is not running ---> Remove this
  * Admin user not created using pre-boarding
  * Wrong username or password entered
  * csm agent not running 

**Solution:**  
  Perform the following steps.  
  1. Wait 30 seconds, and then refresh the CORTX Manager.
  2. Check whether CORTX Manager admin user is created or not  
     Run the below command to check if CORTX Manager admin user is created or not  
     `/usr/bin/consul kv get -recurse cortx/base/user_collection/obj/`
  3. Check the username or password entered  
     If user forgets the password -  
       * Monitor/Manage User - Please contact administrator  
       * Admin User – Delete admin user from consul and do pre-boarding steps.  
         `/usr/bin/consul kv delete cortx/base/user_collection/obj/<admin-user-name>`


## Known Issue 6

**Problem:**  
  Alerts not coming on UI

**Symptoms and causes:**  
  ElasticSearch not running

**Solution:**  
  * Check whether Elasticsearch is running  
    `csm_test -f /opt/seagate/cortx/csm/test/test_data/args.yaml -t /opt/seagate/cortx/csm/test/plans/self_test.pln`  
  * If not active:  
    `systemctl restart elasticsearch (On both Nodes)`


## Known Issue 7

**Problem:**  
  Audit logs view/download

**Symptoms and causes:**  
  * Rsyslog not configured correct
  * Rsyslog not running

**Solution:**    
  1. Check whether rsyslog host and port are correctly configured in csm.conf  
     `csm.conf path : /etc/csm/csm.conf`
  2. Check rsyslog is running -  
     `systemctl status rsyslog`  
  3. If not active -    
     `systemctl start rsyslog`


## Known Issue 8

**Problem:**  
  After SSL Certificate is Uploaded CORTX Manager SSL Page Gets Hanged

**Symptoms and causes:**  
  * Provisioner API Fails for fetching SSL Certificates.

**Solution:**    
  There are some known scenarios where cluster goes into maintenance state and doesn't recovers from it. This happens when STONITH resources didn't came back online. To recover the cluster, it has to be done manually.
  * Manual Recovery steps:  
    1. Use the following command to get back system to normal mode.  
       `cortxcli system startup`
    2. Then check pcs status.
       If haproxy resource is in failed state then the certificate entered is invalid.
    3. Steps to recover:  
       * Remove `/opt/seagate/cortx-prvsnr/srv_user/components/misc_pkgs/ssl_certs/files/stx.pem`  
         Run  
         `$ salt "*" state.apply components.misc_pkgs.ssl_certs `
       * Restart the cluster  
         `pcs cluster stop --all & pcs cluster start --all`


## Known Issue 9

**Problem:**  
  Health Page on CORTX Manager is Blank or has No Data

**Symptoms and causes:**  
  * Schema File for Health map is not Present or File Doesn’t have enough permissions  
    `/opt/seagate/cortx_configs/healthmap/healthmap-schema.json`

**Solution:**    
  * Provide permissions to file  
    `$ chmod 777 /opt/seagate/cortx_configs/healthmap/healthmap-schema.json`


## Known Issue 10

**Problem:**  
  CLI Help Section Shows Only Support Bundle Command in Help after Login

**Symptoms and causes:**  
  * User have not ssh to the system using mgmt_vip
  * csm-agent is Down.

**Solution:**    
  Perform the following steps.
  1. Try connecting to another node to check whether the csm-agent Service is running on the other node. You can check it via command  
     `pcs resource show | grep csm-agent`
  2. If running, use csmcli on this node.
  3. If csm Backend Service is Down on both nodes you won’t be able to access the cli commands. Restart csm_agent with following command.     
     `systemctl restart csm_agent`  
     `pcs resource enable csm-agent`


## Known Issue 11

**Problem:**  
  Stats are not working or not visible or large offset in graph

**Symptoms and causes:**  
  Some of csm-agent, els-search-clone, statsd-clone, kibana resource failed

**Solution:**    
  Perform the following steps.
  1. Check `$ pcs status` to find every service is running (service: csm-agent, els-search-clone, statsd-clone, kibana)
  2. `$ pcs resource cleanup <resource>` Name which got failed
  3. Check time in cluster system and system where browser is running, they can be different timezone but UTC time must be in sync.


## Known Issue 12

**Problem:**  
  Failure to create S3 resources during registration (S3 account, IAM user, bucket)

**Symptoms and causes:**  
  S3 server is unreachable.

**Solution:**    
  1. Check if S3 server is running.  
     ```
     ps aux | grep s3
     netstat -Wnaut | grep 80
     netstat -Wnaut | grep 9080
     ``` 
  2. If it is not, stop the cluster on the complementary node and restart the cluster. That should bring the S3 server back.
     * On the complementary node    
       `pcs cluster stop`
     * On the affected node    
       `pcs cluster stop`  
       `pcs cluster start`


## Known Issue 13

**Problem:**  
  Insufficient swap space leads to unpredictable behavior of s3server

**Symptoms and causes:**  
  S3server fails to start and crashes are observed

**Solution:**    
  Ensure that the swap space is minimum 8837895 MB in cortex nodes, “free –m” will list the swap space


## Known Issue 14

**Problem:**  
  Failure to contact UDS during registration

**Symptoms and causes:**  
  UDS server is unreachable.

**Solution:**    
  * Restart uds service and check if UDS is listening on port 5000.  
    `systemctl restart uds`  
    `netstat -Wnaut | grep 5000`


## Known Issue 15

**Problem:**  
  UDS local volumes are not listed on UDX portal

**Symptoms and causes:**  
  This is due to a known bug in which uds service must be started after csm_agent.

**Solution:**    
  * Restart csm_agent and uds in that order.  
    `systemctl restart csm_agent`  
    `systemctl restart uds`


## Known Issue 16

**Problem:**  
  UDS remote volumes are not listed on UDX portal

**Symptoms and causes:**  
  Network configuration might be filtering UDS volume advertisement over multicast.

**Solution:**    
  UDS volume advertisement is conducted over UDP, multicast address 239.255.43.21, port 5125. Check if there are any network policy restrictions that might be affecting CORTX.


## Known Issue 17

**Problem:**  
  s3 endpoints points to wrong IP address in /etc/hosts file

**Symptoms and causes:**  
  After cluster ip feature is added, the s3 endpoints (s3.seagate.com sts.seagate.com iam.seagate.com sts.cloud.seagate.com) need to point to cluster ip on both the nodes but they point to data interface ip.

**Solution:**    
  1. Update /etc/hosts file on both nodes so that all s3 endpoints point to the cluster ip.
  2. Run following command on primary node to get the cluster ip:  
     ```
     $ salt 'srvnode-1' pillar.item cluster:cluster_ip | tail -1  
     172.19.222.27
     ```   
     put this cluster ip in /etc/hosts against s3 endpoints    
     ```
     $ cat /etc/hosts | grep s3  
     172.19.222.27 s3.seagate.com sts.seagate.com iam.seagate.com sts.cloud.seagate.com
     ```  


## Known Issue 18

**Problem:**  
  pcs status shows some services under Failed Resource Action

**Symptoms and causes:**  
  After the cluster is deployed successfully and all the cortx services are listed as 'started' a few services are listed uneder "Failed Resource Action".

**Solution:**    
  * They are usually harmless if the failed service(s) is(are) already in the Started state. But sometimes, if there are some problems with the cluster also – pcs resource cleanup command may help to recover:  
      1. the error(s) about failed service(s) will be cleaned up from Pacemaker’s history and  
      2. Pacemaker will try to recover/restart the failed service(s).  


## Known Issue 19

**Problem:**  
  Stonith resource configuration is not correct

**Symptoms and causes:**  
  * Pacemaker stonith resources represent fencing devices which are supposed to power off / reboot malfunctioning nodes in order to avoid data corruption.  
  * Pacemaker stonith resources have attributes intended to store fencing device configuration such as: IP address, login, password, etc. Attribute values shall correspond to actual device configuration. In case configuration changes or it was initially incorrect, pacemaker stonith resource gets disabled and can’t function properly. It is marked as “Stopped (Disabled)” in pacemaker status.  
  * Example of pcs status output indicating that stonith resource configuration may be incorrect:  
    ```
    Failed Resource Actions:
    * stonith-c1_start_0 on srvnode-2 'unknown error' (1): call=344, status=Error, exitreason='',
    last-rc-change='Wed Oct 21 17:47:34 2020', queued=0ms, exec=1992ms
    ```

**Solution:**    
  In order to fix pacemaker stonith resource configuration, following approach is suggested.  
    1. Disable affected stonith resources.  
       `pcs stonith disable stonith-c1` or  
       `pcs stonith disable stonith-c2`  
        Example: 
        `pcs stonith disable stonith-c1`
    2. Update required attributes.  
       `pcs stonith <device-id> <attributes-list>`  
       Example:   
       `pcs stonith update stonith-c1 ipaddr=10.2.17.26 login=new_admin`  
    3. Verify that attributes have been updated.
       `pcs stonith show --full`
    4. Enable stonith resources.  
       `pcs stonith enable <device-id>`  
       `pcs stonith show stonith-c1` or   
       `pcs stonith show stonith-c2`  
    5. Cleanup errors to make pacemaker try affected resource again, if it wasn’t done automatically.  
       Optional step. 
       `pcs resource cleanup`  


## Known Issue 20

**Problem:**  
  After Cortx stack deployment, haproxy service fails to start.

**Symptoms and causes:**  
  After a successful deployment haproxy service fails to start.

**Solution:**    
  Restart the haproxy service on both nodes using following command, run this on primary node:  
  `salt '*' service.start haproxy`  


## Known Issue 21

**Problem:**  
  Deployment fails to setup NodeJS

**Symptoms and causes:**  
  The deploy-cortx script fails with following error while provisioning the nodejs component:  
  ```
  srvnode-1:
  ----------
  ID: Extract Node.js
  Function: archive.extracted
  Name: /opt/nodejs
  Result: False
  Comment: Error: HTTP 500: Internal Server Error reading http://nodejs.org/dist/v12.13.0/node-v12.13.0-linux-x64.tar.xz
  Started: 19:39:42.145335
  Duration: 1478.155 ms
  Changes:
  ----------
  ID: Check nodejs version
  Function: cmd.run
  Name: /opt/nodejs/node-v12.13.0-linux-x64/bin/node -v
  Result: False
  Comment: One or more requisite failed: components.misc_pkgs.nodejs.Extract Node.js
  Started: 19:39:43.624650
  Duration: 0.006 ms
  Changes: This is not completely root caused but initial investigation suggests that it happens due to intermittent network outage.
  ```

**Solution:**    
  Rerun the component again:  
  `$ salt '*' state.apply components.misc_pkgs.nodejs.teardown && salt '*' state.apply components.misc_pkgs.nodejs`  


## Known Issue 22

**Problem:**  
  Deployment fails to install Motr

**Symptoms and causes:**  
  * deployment script fails to provision motr with cpio error:  
  ```
  ID: Install MOTR 
  Function: pkg.installed
  Result: False
  Comment: Error occurred installing package(s). Additional info follows:
  errors:
  - Running scope as unit run-95141.scope.
  Loaded plugins: enabled_repos_upload, package_upload, product-id, search-
  : disabled-repos, subscription-manager
  This system is not registered with an entitlement server. You can use subscription-manager to register.
  Resolving Dependencies
  --> Running transaction check
  ---> Package cortx-motr cortx-core.x86_64 0:1.0.0-224_git71cd330a1_3.10.0_1062.el7 will be installed
  --> Finished Dependency Resolution
  Dependencies Resolved
  ================================================================================
  Package Arch Version Repository
  Size
  ========================================================
  Installing:
  cortx-motr cortx-core x86_64 1.0.0-224_git71cd330a1_3.10.0_1062.el7 cortxcore 28 M
  Transaction Summary
  ==============================================================
  Install 1 Package
  Total download size: 28 M
  Installed size: 141 M
  Downloading packages:
  Running transaction check
  Running transaction test
  Transaction test succeeded
  Running transaction
  Installing : cortx-motr cortx-core-1.0.0-224_git71cd330a1_3.10.0_1062.el7.x86_64 1/1Error unpacking rpm package cortx-core-1.0.0-224_git71cd330a1_3.10.0_1062.el7.x86_64
  error: unpacking of archive failed on file /usr/libexec/motr: cpio: rename
  Uploading Package Profile
  Verifying : cortx-motr cortx-core-1.0.0-224_git71cd330a1_3.10.0_1062.el7.x86_64 1/1
  Failed:
  cortx-motr cortx-core.x86_64 0:1.0.0-224_git71cd330a1_3.10.0_1062.el7
  Complete!
  Uploading Enabled Repositories Report
  Started: 14:10:33.628967
  Duration: 19456.695 ms
  Changes:
  ----------
  ```  
  * The error is because the rpm name of motr got changed to cortx-motr from build #1436.  
  * This occurs if the system is not freshly re-imaged.

**Solution:**    
  Delete the following file and retry again, following command does the same:    
  `$ salt '*' cmd.run "rm -rf /usr/libexec/motr*" && ./deploy-cortx --iopath-states --ha-states --ctrlpath-states`


## Known Issue 23

**Problem:**  
  deployment script fails to provision openldap on srvnode-2

**Symptoms and causes:**  
  Root cause of below issue is cluster_id miss-match across nodes:  
  ```
[INFO Apr 15 04:47 ]: Applying 'components.misc_pkgs.openldap' for srvnode-2 [98/1906]
srvnode-2:
Data failed to compile:
----------
Rendering SLS 'base:components.misc_pkgs.openldap.config.base' failed: Jinja error: Decryption failed
Traceback (most recent call last):
File "/usr/lib64/python3.6/site-packages/cryptography/fernet.py", line 104, in _verify_signature
h.verify(data[-32:])
File "/usr/lib64/python3.6/site-packages/cryptography/hazmat/primitives/hmac.py", line 66, in verify
ctx.verify(signature)
File "/usr/lib64/python3.6/site-packages/cryptography/hazmat/backends/openssl/hmac.py", line 74, in verify
raise InvalidSignature("Signature did not match digest.")
cryptography.exceptions.InvalidSignature: Signature did not match digest.
During handling of the above exception, another exception occurred:
Traceback (most recent call last):
File "/usr/lib/python3.6/site-packages/cortx/utils/security/cipher.py", line 49, in decrypt
decrypted = Fernet(key).decrypt(data)
File "/usr/lib64/python3.6/site-packages/cryptography/fernet.py", line 75, in decrypt
return self._decrypt_data(data, timestamp, ttl)
File "/usr/lib64/python3.6/site-packages/cryptography/fernet.py", line 117, in _decrypt_data
self._verify_signature(data)
File "/usr/lib64/python3.6/site-packages/cryptography/fernet.py", line 106, in _verify_signature
raise InvalidToken
cryptography.fernet.InvalidToken
During handling of the above exception, another exception occurred:
Traceback (most recent call last):
File "/usr/lib/python3.6/site-packages/salt/utils/templates.py", line 392, in render_jinja_tmpl
output = template.render(**decoded_context)
File "/usr/lib/python3.6/site-packages/jinja2/environment.py", line 989, in render
return self.environment.handle_exception(exc_info, True)
File "/usr/lib/python3.6/site-packages/jinja2/environment.py", line 754, in handle_exception
reraise(exc_type, exc_value, tb)
File "/usr/lib/python3.6/site-packages/jinja2/_compat.py", line 37, in reraise
raise value.with_traceback(tb)
File "<template>", line 3, in top-level template code
File "/var/cache/salt/minion/extmods/modules/lyveutil.py", line 20, in decrypt
retval = (Cipher.decrypt(cipher_key, secret.encode("utf-8"))).decode("utf-8")
File "/usr/lib/python3.6/site-packages/cortx/utils/security/cipher.py", line 51, in decrypt
raise CipherInvalidToken(f'Decryption failed')
cortx.utils.security.cipher.CipherInvalidToken: Decryption failed; line 3

Cause:
$ salt "*" grains.get cluster_id
srvnode-1:
1fc03122-d7d4-4ee4-849a-cf0a1709f46a
srvnode-2:
eb21357f-41eb-4a7b-b94e-0c48e51cbfd5
  ```

**Solution:**    
  ```
# Fix

$ cluster_id_var=$(salt-call grains.get cluster_id --output=newline_values_only); ssh srvnode-2 "sed -i 's/cluster_id:.*/cluster_id: ${cluster_id_var}/g' /etc/salt/grains"; 

salt "*" saltutil.refresh_grains
srvnode-1:
True
srvnode-2:
True

# Confirm
$ salt "*" grains.get cluster_id
srvnode-1:
1fc03122-d7d4-4ee4-849a-cf0a1709f46a
srvnode-2:
1fc03122-d7d4-4ee4-849a-cf0a1709f46a

# Reset Openldap
$ salt "*" state.apply components.misc_pkgs.openldap.teardown

# Resume Provisioner
$ sh /opt/seagate/cortx/provisioner/cli/deploy-cortx
```  


## Known Issue 24

**Problem:**  
  deploy-cortx fails during storage component while make/enable swap partition

**Symptoms and causes:**  
  Open the deploy log and check if there are any error related to swap:  
  ```
118678 ----------

ID: Make SWAP partition

Function: cmd.run

Name: mkswap -f /dev/disk/by-id/dm-name-mpatho4 && sleep 5

Result: False

Comment: Command "mkswap -f /dev/disk/by-id/dm-name-mpatho4 && sleep 5" run

Started: 06:30:15.836772

Duration: 11.086 ms

Changes:

----------

pid:

249129

retcode:

1

stderr:

/dev/disk/by-id/dm-name-mpatho4: Device or resource busy

stdout:

----------

ID: Enable swap

Function: mount.swap

Name: /dev/disk/by-id/dm-name-mpatho4

Result: False

Comment: One or more requisite failed: components.system.storage.config.Make SWAP partition

Started: 06:30:15.849606

Duration: 0.003 ms

Changes:

----------
```  
  The root cause is unknown as of now, but mostly it's due to the timing issue.  

**Solution:**    
  Even after the above error in log file the swap gets enabled most of the time. Check if the swap is enabled, if so, rerun the deployment script command.  
  Check what is the metadata device:  
  ```
provisioner pillar_get cluster

metadata_device:

- /dev/disk/by-id/dm-name-mpatho

--

metadata_device:

- /dev/disk/by-id/dm-name-mpatha

Check if SWAP is mounted on these devices

[root@smc39-m09 ~]# lsblk | grep SWAP

├─mpatho4 253:13 0 7.8T 0 part [SWAP]

├─mpatho4 253:13 0 7.8T 0 part [SWAP]

[root@smc39-m09 ~]# ssh srvnode-2 "lsblk | grep SWAP"

├─mpatha4 253:17 0 7.8T 0 part [SWAP]

├─mpatha4 253:17 0 7.8T 0 part [SWAP]

[root@smc39-m09 ~]#
  ```  
  If SWAP is mounted on the metadata device partition, you can simply ignore this error and resume provisioner.  


## Known Issue 25

**Problem:**  
  deployment script command fails during openldap.  

**Symptoms and causes:**  
  The openldap component fails, this typically happens if the deployment has previously failed with partial OpenLDAP setup.  
  The deployment script logs shows following error:  
  ```
----------

ID: Configure openldap syncprov_mod

Function: cmd.run

Name: ldapadd -Y EXTERNAL -H ldapi:/// -f /opt/seagate/cortx-prvsnr/generated_configs/ldap/syncprov_mod.ldif

Result: False

Comment: Command "ldapadd -Y EXTERNAL -H ldapi:/// -f /opt/seagate/cortx-prvsnr/generated_configs/ldap/syncprov_mod.ldif" run

Started: 02:40:20.261706

Duration: 15.513 ms

Changes:

----------

pid:

26464

retcode:

80

stderr:

SASL/EXTERNAL authentication started

SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth

SASL SSF: 0

ldap_add: Other (e.g., implementation specific) error (80)

additional info: <olcModuleLoad> handler exited with 1

stdout:

adding new entry "cn=module,cn=config"

----------
  ```

**Solution:**    
  Teardown the openldap and run deployment script again.
  ```
salt '*' state.apply components.misc_pkgs.openldap.teardown

provisioner deploy_dual
  ```


## Known Issue 26

**Problem:**  
  S3 client not able to connect the S3 endpoint. One may see error message like “Could not connect to the endpoint URL” or “Name or service not known”

**Symptoms and causes:**  
  This is due to request not able to reach to s3 end point either due to network issue from client to s3 endpoint or s3 end point being incorrect

**Solution:**    
  * Verify that your network can connect to those Seagate S3 endpoints on port 443 (for https connection) or port 80 (http connection).  
  * Example: below commands (assuming endpoint to be s3.seagate.com) can be used to check for connectivity.  
    `ping s3.seagate.com`  
    `telnet s3.seagate.com 443`  
    `nslookup s3.seagate.com`  


## Known Issue 27

**Problem:**  
  S3 client requests failing.

**Symptoms and causes:**  
  S3 requests first goes to the haproxy and from there its forwarded to any of the active s3server instances, s3server instances processes the request and then sends the response back to s3client via haproxy. Haproxy does logging of these requests.

**Solution:**    
  1. Look for the request details in haproxy log (/var/log/haproxy.log).  
  2. Example:  
     The above snippet from haproxy log says that there were two PUT requests,  
     * Request 1: PUT request for bucket seagatebucket, It succeeded as http status code is 200 there  
     * Request 2: PUT request for object test.txt to bucket seagatebucket, This request failed with http status code 403  
  Haproxy Log format details can be found in https://www.haproxy.org/download/1.5/doc/configuration.txt  
  Various http error codes with respect to S3 can be found in https://docs.aws.amazon.com/AmazonS3/latest/API/ErrorResponses.html#ErrorCodeList  


## Known Issue 28

**Problem:**  
  S3 clients (e.g., s3cmd or aws s3api/aws s3) get “ServiceUnavailable” with the message “Reduce your request rate”.

**Symptoms and causes:**  
  This could be due to S3 server and/or Auth server NOT running. Use following commands to identify the cause further.  
  `$ pcs status`  
  Where,  
  Look for s3server entries, if any of the s3server entry does not show in "started" state then it is not up/running.  
  `$ systemctl status s3authserver`  
  The above command indicates S3 Auth server is running or not.    
  Note: You must have the following user privileges to run the above commands.  
     * User should ssh using mgmt_vip  
     * User should ssh to the system using “cortxub”  

**Solution:**    
  * Start S3 server and/or S3 Auth server, if they are not running.  
  * To start S3 Auth server, execute:  
    `$ pcs resource restart s3auth-clone`  
  * To start S3 server, execute:  
    `$ pcs resource restart <resource_id>`  
  * For node1:  
    `<resource_id> := [s3server-c1-1, s3server-c1-2,...s3server-c1-11]`  
  * For node2:  
    `<resource_id> := [s3server-c2-1, s3server-c2-2,...s3server-c2-11]`  


## Known Issue 29

**Problem:**  
  An error occurred (504) when calling the CreateBucket operation (reached max retries: 4): Gateway Timeout

**Symptoms and causes:**  
  S3 clients fails with ‘Gateway Timeout’ error. It could be that the object store services are down, with S3 server still running.  
  ```
  get output of 'pcs status' on any node (x) of cluster, and then check the status of Resource Group: "c<x>", where x=1 for node1, and x=2 for node2. 
  Ensure this resource group is having all it's sub resources running (not in stopped state)
  ```  
  The above command lists the pid(s) of object store Mero services. If result is empty, it indicates object store services are down.

**Solution:**    
  * Start object store services, if not running.  
    `pcs resource restart c1`  
    `pcs resource restart c2`  


## Known Issue 30

**Problem:**  
  ‘s3iamcli’ tool gets 503 service unavailable.    
  Example: An error occurred (503) when calling the ListAccounts operation: ServiceUnavailable  

**Symptoms and causes:**  
  It could be due to either HAproxy or S3 Auth server not running.

**Solution:**    
  1. Make sure both HAproxy and S3 Auth server are running.  
     `$ pcs resource restart <resource_id>`
  2. For node1:
     `pcs resource restart haproxy-c1`  
  3. For node2:  
     `pcs resource restart haproxy-c2`  
     `pcs resource restart s3auth-clone`  


## Known Issue 31

**Problem:**  
  “Failed to read ldapEntry” is seen in Auth server log (/var/log/seagate/auth/server /app.log) after running ‘s3iamcli’ command, e.g., “s3iamcli CreateAccount …”  
  The account is not created, and gives following error message-  
  An error occurred (InternalFailure): The request processing has failed because of an unknown error, exception or failure  

**Symptoms and causes:**  
  This could be due to authentication of S3 Auth server with Openldap getting failed. This might be due the encrypted/hashed password used by S3 Auth server for authenticating against Openldap is incorrect.  

**Solution:**    
  * Make sure that the correct password is set for the admin account in Openldap. Also, make sure that the same encrypted password is set on all the nodes running Openldap in a cluster.  
  * To check if password is set correctly in Openldap, run following commands:  
    `ldapsearch -w <Openldap password> -b "dc=s3,dc=seagate,dc=com" -x -D "cn=admin,dc=seagate,dc=com"`  
  * If the above command returns some information, it implies that the password is set correctly, else there is a mismatch of password used by S3 Auth server from the one stored by Openldap during the authentication of S3 Auth server with Openldap.  
  * To reset password in S3 Auth server to the one used in Openldap, execute following commands:  
    `cd /opt/seagate/cortx/auth java -jar AuthPassEncryptCLI-1.0-0.jar -s <Openldap password for sgiamadmin>`  
  * Example:  
    `java -jar AuthPassEncryptCLI-1.0-0.jar -s ldapadmin`  
  * Edit "./resources/authserver.properties". Set 'ldapLoginPW' with the encrypted password obtained in step (2) above.  


## Known Issue 32

**Problem:**  
  SSL Verification failed is seen while running s3 clients, e.g., s3iamcli, aws cli, in secure mode (https).

**Symptoms and causes:**  
  This could be due to missing certificate file or incorrect certificate file present in the required location.  

**Solution:**    
  1. Check if certificate file(ca.crt) is available at following location:  
       a. On the provisioned node, certificate location /etc/ssl/stx-s3-clients/s3/ca.crt.  
     * Copy above certificate to your s3client client machine (see below on where to copy the certificate file on client machine)  
  2. Client machine - Update client configuration with correct path pointing to ‘ca.crt’.  
     * For aws cli:  
       - config file location: /root/.aws/config  
       - Update “ca_bundle = <path_to_ca.crt>”  
     * For s3cmd:  
       - config file : /root/.s3cfg  
     * Update “ca_certs_file = <path_to_ca.crt>”  


## Known Issue 33

**Problem:**  
  Failed to start “s3backgroundproducer” service on primary node of a cluster.

**Symptoms and causes:**  
  During startup of cluster or during failover to another node, resource ‘s3backprod’ (which corresponds to “s3backgroundproducer” service) may fail to start with error code “203” in /var/log/messages. This could be possibly due to some issue during the installation of S3 server (during provisioning on the node).  

**Solution:**    
  ```
  systemctl restart s3backgroundproducer
  chmod +x /opt/seagate/cortx/s3/s3backgrounddelete/s3backgroundproducer
  chmod +x /opt/seagate/cortx/s3/s3backgrounddelete/s3backgroundconsumer
  ```  


## Known Issue 34

**Problem:**  
  How to check SSPL and RabbitMQ service status on system?  

**Symptoms and causes:**  
  

**Solution:**    
  Perform the following steps.  
  1. SSPL  
     `systemctl status sspl-ll.service`   
     Service status should be Active: active (running)  
  2. RabbitMQ  
     `systemctl status rabbitmq-server.service`   
     Service status should be Active: active (running)  
  3. Check status of all cluster node.   
     `pcs cluster status`  
  4. Check status of all resources and resource groups.   
     `pcs resource`  


## Known Issue 35

**Problem:**  
  How to collect just SSPL support bundle which would include logs, configs?  

**Symptoms and causes:**  
  N/A

**Solution:**    
  Perform the following steps.  
  1. SSPL log file location /var/log/cortx/sspl//sspl.log  
  2. Execute support bundle script /opt/seagate/cortx/sspl/bin/sspl_setup support_bundle to collect all sspl logs.  
     `$ /opt/seagate/cortx/sspl/bin/sspl_setup support_bundle <ID> <Path that where support bundle generates.>`  
  Note:  
  <ID> can be any unique value, it will get append to support bundle filename.  
  Entered path and folder need to already exist in the given system directory.  
  Example:  
  ```
$ mkdir -p /tmp/support_bundle/sat001/
$ /opt/seagate/cortx/sspl/bin/sspl_setup support_bundle sat001 "/tmp/support_bundle/sat001/"
SSPL Support Bundle File Uploaded Successfully...!
SSPL Support Bundle Location: /tmp/support_bundle/sat001/sspl/sspl_sat001.tar.gz
  ```


## Known Issue 36

**Problem:**  
  How to get or update config values in consul?    
  SSPL reads configuration values from consul during init. To successfully restart/start SSPL, consul must be installed on node server and correct config value needed in the consul  

**Symptoms and causes:**  
  N/A  

**Solution:**    
  Perform the following steps.  
  1. Check consul is installed or not.  
     `/usr/bin/consul -v`  
  2. Get config value from consul.  
     `/usr/bin/consul kv get component/config/section/key`    
  Example:  
  `/opt/seagate/cortx/hare/bin/consul kv get sspl/config/NODEDATAMSGHANDLER/disk_usage_threshold`  
  1. Update value in consul.  
     `/usr/bin/consul kv put component/config/section/key “value”`  
  2. Check storage enclosure configuartion.  
     `/usr/bin/consul kv get --recurse sspl/config/STORAGE_ENCLOSURE`  


## Known Issue 37

**Problem:**  
  How to change sspl-ll log-level?  
  Supported LOG_LEVELS: “DEBUG”, “INFO”, “WARNING”, “ERROR”, “CRITICAL”.  

**Symptoms and causes:**  
  N/A  

**Solution:**    
  SSPL log level can be dynamically changed by updating log level value in consul. No sspl restart is required to bring this log level into effect.  
  `/usr/bin/consul kv put sspl/config/SYSTEM_INFORMATION/log_level <log-level>`  
  Example:  
  `/usr/bin/consul kv put sspl/config/SYSTEM_INFORMATION/log_level DEBUG`  
  `/usr/bin/consul kv put sspl/config/SYSTEM_INFORMATION/log_level INFO`  


## Known Issue 38

**Problem:**  
  In cluster, SSPL should be running in Master/Slave mode. That is one instance of SSPL running on one node should be Master and another instance on other node should run as Slave. To confirm this check pcs status.  
  Master instance SSPL should be in active state. Check this using file /var/cortx/sspl/data/state.txt.  

**Symptoms and causes:**  
  N/A  

**Solution:**    
  Perform the following steps.  
  1. Check pcs status.  
     `$ pcs status`
  2. Check SSPL state on master node.  
     `$ cat /var/cortx/sspl/data/state.txt`  


## Known Issue 39

**Problem:**  
  How to run self-test for SSPL?  
  Self-Test module contains test cases for some sensors and actuators.  
  Before executing self-test make sure SSPL and RabbitMQ service is running.  

**Symptoms and causes:**  
  N/A

**Solution:**    
  Perform the following steps.
  1. `$ cd /opt/seagate/cortx/sspl/bin/`  
  2. `$ ./sspl_test self`  


## Known Issue 40

**Problem:**  
  RabbitMQ failed to start post reboot.  
  OR  
  RabbitMQ crashed after disabling the port of active sspl node    

**Symptoms and causes:**  
  RabbitMQ service goes in failed state.  
  This is due to network failure (for example when lnet service fails or power failure) or interface goes down, it affects the RabbitMQ server running 
  on that node. As, RabbitMQ is in a cluster, it fails to contact to another node and hence it fails too. So, pcs mark that resource as stopped. Once, 
  it is marked as stopped, someone manually needs to reset the fail count so that it will be restarted and monitored again by pacemaker. both RabbitMQ 
  nodes goes down. So, each node's RabbitMQ will wait for other node to come up and eventually they fail to start.

**Solution:**    
  1. `$ pcs resource cleanup rabbitmq`   
  If it is not working then reset the RabbitMQ.  
  1. `$ rm -rf /var/log/rabbitmq`  
  2. `$ rm -rf /var/lib/rabbitmq/mnesia`  
  3. `$ rm /var/lib/rabbitmq/.erlang.cookie`  
  4. `$ systemctl start rabbitmq-server`  


## Known Issue 41

**Problem:**  
  Realstor enclosure level alerts not seen on CORTX Manager or RabbitMQ.  

**Symptoms and causes:**  
  RealStor plugins are not enabled or sspl not in active state on master node.  

**Solution:**    
  Perform the following steps.  
  1. Check sspl status on master node using pcs.  
     `$ pcs status`  
  2. If sspl is not active on master node, then put sspl in active state.  
     a. $ echo "state=active" > /var/cortx/sspl/data/state.txt  
     b. PID=`/sbin/pidof -s /usr/bin/sspl_ll_d`  
     c. kill -s SIGHUP $PID  


## Known Issue 42

**Problem:**  
  Motr clients not able to communicate with motr  

**Symptoms and causes:**  
  If m0d process[pgrep m0d] are not running.  

**Solution:**    
  Perform the following steps.  
  1. First of all, collect the forensic data:  
     * Check motr related crashes in the journalctl logs.  
     * For the crashed motr process, check core.<pid> and m0trace.<pid>  
     * If core exist, “collect motr logs using CORTX Manager ”.  
  2. If Lnet communication failed:  
     * Check for lnet interfaces up or not.  
     * Check lnetctl ping <othernode_ip@o2ib>  
     * Check same on other node as well.  
     * If lnetctl ping is not working then, either check firewall or iptable cleanup needs to be done. Restart cluster using “Stop Node and Start Node on both nodes from CORTX Manager.”  
  3. Check if /var/motr[ mount | grep “/var/motr”] is mounted to a multipath device and in a RW mode.  
     * Check the storage side connection.  


## Known Issue 43

**Problem:**  
  If IO hangs seen from client side.  

**Symptoms and causes:**  
  Hung fom messages may found in journalctl logs.  
  `WARN [fop/fom.c:353:hung_fom_notify] FOP HUNG[[343:211825602] seconds in processing`  

**Solution:**    
  a. lctl list_nids.  
  b. lnetctl ping <list_nids>  
  c. pcs status -to read the cluster status  


## Known Issue 44

**Problem:**  
  If cluster does not startup when the second node is powered OFF.  

**Symptoms and causes:**  
  Journal logs have error rc=-113  
  Check for lnet interfaces up or not.  
    * Check lnetctl ping <ip@o2ib>   

**Solution:**    
  Power on Node2 and make sure Node1 is powered ON.   
  Run ‘pcs resource cleanup’ or Stop Node and Start Node from CORTX Manager  


## Known Issue 45

**Problem:**  
  If known data corruption is found  

**Symptoms and causes:**  
  If there are frequent multiple crash dumps found, check for data corruption.  

**Solution:**    
  To detect the data corruption, execute m0iscorrupt utility  
  ```
# m0iscorrupt [root@ssc-vm-c-1846 ~]# m0iscorrupt
--help usage: m0iscorrupt [-h] [--journal JOURNAL] [--reportbug REPORTBUG]
optional arguments: -h, --help show this help message and exit
--journal JOURNAL, -j JOURNAL Input Journal File
--reportbug REPORTBUG, -r REPORTBUG
Input m0reportbug.txt File Checking for data corruption in... 
-> Symlinks...Not found 
-> Current backtraces...Ok 
-> Current journal...
*********************************************** There are signs of known data corruption. ***********************************************

Corruption Backtraces 
----------------------- 
['m0_be_alloc_aligned'] 
['m0_be_btree_insert'] 
['m0_be_emap_paste'] 
['m0_stob_punch'] 
----------------------- 
In this case Data corruption is detected.
  ```  
  ```
[root@ssc-vm-c-122 ~]# /usr/sbin/m0iscorrupt 
Checking for data corruption in... 
-> Symlinks...Not found 
-> Current backtraces...Ok 
-> Current journal...Ok

******************************* 
   No known data corruption. 
*******************************
  ```  
  In this case of no data corruption detected.   
  If data corruption is detected, refer “MOTR metadata reset procedure “  


## Known Issue 46

**Problem:**  
  Salt nodes don’t respond.  

**Symptoms and causes:**  
  CORTX Manager CLI/GUI getting error on S3 user list page. All salt commands can be failed when they are executed on all nodes. Salt minions return the following error message.  
  ```
  Minion did not return. [No response]
  The minions may not have all finished running and any remaining minions will return upon completion. To look up the return data for this job later, 
  run the following command
  ```  

**Solution:**    
  1. Execute on each node the following commands:  
     `$ systemctl restart salt-master`  
     `$ systemctl restart salt-minion`    
  2. To check if commands help, execute:  
     `$ salt “*” test.ping`  
  3. The successful output should be:  
     ```
     srvnode-2:  
     True  
     srvnode-1:  
     True  
     ```  


## Known Issue 47

**Problem:**  
  Realstor enclosure level alerts not seen on CSM GUI or RabbitMQ.  

**Symptoms and causes:**  
  RealStor plugins are not enabled or sspl not in active state on master node.  

**Solution:**    
  Perform the following steps.  
  1. Check sspl status on master node using pcs.  
     `$ pcs status`  
  2. If sspl is not active on master node, then put sspl in active state.  
     a. $ echo "state=active" > /var/cortx/sspl/data/state.txt  
     b. PID=`/sbin/pidof -s /usr/bin/sspl_ll_d`  
     c. kill -s SIGHUP $PID  


## Known Issue 48

**Problem:**  
  Upon node replacement we install provisioner packages (cortx-prvsnr and python36-cortx-prvsnr) on a new node before update repository is available there, so old (factory) versions of them are installed. It is not an issue for other CORTX packages since they are installed after update repository is attached.  

**Symptoms and causes:**  
  N/A

**Solution:**    
  Run the following commands after replacement logic on the new node:  
  ```
salt-call state.apply components.provisioner.update
salt-call state.sls_id salt_master_config_updated components.provisioner.salt_master.config
salt-call state.sls_id salt_minion_config_updated components.provisioner.salt_minion.config
systemctl restart salt-minion salt-master
  ```  
  and then ensure that minions are reachable from all nodes:  
  `salt '*' test.ping`  


## Known Issue 49

**Problem:**  
  CORTX Manager reports critical condition on node health PSU. This is possibly due to missing IPMI SEL entry seen in Supermicro servers for PSU state change (known issue with IPMI on Supermicro). This results in False Node Server PSU Fault alert being shown in CORTX Manager    

**Symptoms and causes:**  
  N/A

**Solution:**    
  'ipmitool sdr' command can be used to validate current PSU state and to verify if the alert is real or not.  


## Known Issue 50

**Problem:**  
  CORTX service port configuration  
  During the factory deployment addition of service interface in config.ini is missed  

**Symptoms and causes:**  
  N/A  

**Solution:**    
  The factory person may miss to put in the additional management interface name in config.ini during the factory install then following is the way to configure the service port manually.  
  Note: Run the following steps on primary node.  
  1. Configure the cluster pillar to have additional mgmt interface mentioned  
     First, check the current value of the management interface in cluster pillar:  
     `[root@sm35-r5 ~]# salt srvnode-1 pillar.get cluster:srvnode-1:network:mgmt_nw:ifacesrvnode-1: eno1`  
  2. Update the pillar to have additional mgmt interface (eno2)  
     `[root@sm35-r5 ~]# provisioner pillar_set cluster/srvnode-1/network/mgmt_nw/iface [\"eno1\", \"eno2\"]`  
  3. Confirm the cluster pillar is updated with new interface:  
     `[root@sm34-r5 ~]# salt srvnode-1 pillar.get cluster:srvnode-1:network:mgmt_nw:ifacesrvnode-1: - eno1 - eno2`  
  4. Run the following command to configure the eno1 as a support port.  
     `[root@sm34-r5 ~]# salt srvnode-1 state.apply components.system.network.mgmt.support_port`  
  5. Check if IP 10.100.100.100 got assigned to the eno2 interface:  
     ```
     3: eno2: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc mq state DOWN group default qlen 1000 link/ether 3c:ec:ef:4a:96:01 brd 
     ff:ff:ff:ff:ff:ff inet 10.100.100.100/24 brd 10.100.100.255 scope global eno2 valid_lft forever preferred_lft forever  
     ```  
   Once the IP is listed as shown above, follow the section 9.1 of user guide to connect the laptop to eno2 port using ethernet cable.  


## Known Issue 51

**Problem:**  
  When using DHCP for network configuration, an incorrect entry of DNS server during OnBoarding process may lead to corrupted /etc/resolv.conf  
  When using DHCP server for network configuration, /etc/resolv.conf is managed by the DHCP client. In case user enters incorrect information about DNS servers during the onboarding process, the naming resolution may stop working and it will have a cascading effect throughout the cluster.    
  The user also may not be able to correct the settings via WebUI.     

**Symptoms and causes:**  
  N/A

**Solution:**    
  Perform the following steps.  
  1. Login to the Server-A  
  2. Become root. Run: `sudo su`  
  3. Update content of /etc/resolv.conf on Server-A from the DHCP server. Run:  
     `dhclient $(salt-call pillar.get cluster:srvnode-1:network:mgmt_nw:iface:0 --output=newline_values_only)`  
  4. Prepare to update contect of /etc/resolv.conf on Server-B. Run:  
     ```
     pvt_data_ip_node_2=$(salt-call pillar.get cluster:srvnode-2:network:data_nw:pvt_ip_addr --output=newline_values_only) 
     mgmt_public_nw_if=$(salt-call pillar.get cluster:srvnode-2:network:mgmt_nw:iface:0 --output=newline_values_only)
     ```
  5. Update content of /etc/resolv.conf on Server-B from the DHCP server. Run:  
     `ssh -i /root/.ssh/id_rsa_prvsnr ${pvt_data_ip_node_2} "dhclient ${mgmt_public_nw_if}"`  
  This concludes the update of corrupted /etc/resolv.conf.  


## Known Issue 52

**Problem:**  
  Services are running in degraded mode for long time and noticed any fault resolved alert missing for hw.  
  HA handle hardware and resource dependency using sspl alert and store fault in consul key and remove key if fault alert captured. If node or sspl is 
  restarted, sspl wont generate any fault-resolved alert, for any fault alert raised before restart or reboot. If HA miss fault resolve alert then 
  consul key will remain and service may start running in degraded mode.    

**Symptoms and causes:**  
  N/A  

**Solution:**    
  1. Check consul key  
     `$ consul kv get -recurse cortx/base/ha`  
     It may have one of following fault:  
     * management nw/cable fault key: cortx/base/ha/obj/node/<srvnode-name>/<nw|cable>/mgmt/<timestamp>  
     * public data nw/cable fault key: cortx/base/ha/obj/node/<srvnode-name>/<nw|cable>/data/<timestamp>  
     * SAS cable fault: cortx/base/ha/obj/node/<srvnode-name>/sas/SASHBA-0/<timestamp>  
     * Enclosure controller/connetivity : cortx/base/ha/obj/enclosure/0/<controller|connectivity>/node/<srvnode-name>/<timestamp>  
  2. Check hw if any hw problem is resolved and key still exists.  
     * Check if there is any management key in consul and management network up on both node then delete this key.  
       `$ consul kv delete cortx/base/ha/obj/node/<srvnode-name>/<nw|cable>/mgmt/<timestamp>`  
     * Check if there is any key for public data nw/cable and public data nw is up on both node then delete consul key  
       `$ consul kv delete cortx/base/ha/obj/node/<srvnode-name>/<nw|cable>/data/<timestamp>`  
     * Check if all SAS cable are connected and up and there is key in consul for sas fault then delete that key  
       `$ consul kv delete cortx/base/ha/obj/node/<srvnode-name>/sas/SASHBA-0/<timestamp>`  
     * Check if any key related to enclosure and controller and enclosure controller/connectivity working then delete key  
       `$ consul kv delete cortx/base/ha/obj/enclosure/0/<controller|connectivity>/node/<srvnode-name>/<timestamp>`  
     * Consul key Example: cortx/base/ha/obj/node/srvnode-1/nw/mgmt/1608569934  
  3. Perform cleanup.  
     `$ pcs resource cleanup`  