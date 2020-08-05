[[_TOC_]]

# Deploy OVA and create VM on ESXi host.

Download latest OVA from- http://ci-storage.mero.colo.seagate.com/prvsnr/vendor/centos/images/

Download OVA for VMware version.

Note- Please refer https://docs.vmware.com/en/VMware-vSphere/6.7/com.vmware.vsphere.vm_admin.doc/GUID-17BEDA21-43F6-41F4-8FB2-E01D275FE9B4.html to understand how to deploy VM on ESXi host using OVA.

Login to ESXi host in web browser https://10.237.134.204/ui/#/login using correct credentials. 

### Update VM CPU and RAM
After creating new VM, please Edit VM and update settings to 4VCPU and 8GB RAM as below.
![image](uploads/78c17f03e477fe0ecd36d40b34bf0b06/image.png)

### Increase Data and MetaData disk as required.
![image](uploads/bce2af327ccbd60bd180b62172557ea8/image.png)


# Modify/Check VM
**Making any changes in `/etc/hosts` is not encouraged anymore.**

~~## Modify /etc/hosts entries in Deployed VM.~~
~~Power ON VM and Login using putty with default credentials. i.e. root/seagate~~ . 

~~Note- Provide IP of your VM~~

~~`[root@eosnode-1 ees-prvsnr]# cat /etc/hosts`~~

 
~~`127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4`~~ . 


~~`::1         localhost localhost.localdomain localhost6 localhost6.localdomain6`~~ . 

~~`# Cluster`~~ . 


~~`#172.16.10.101 eosnode-1`~~ . 


~~`#172.16.10.102 eosnode-2`~~ . 


~~`10.237.128.101 eosnode-1`~~ . 


~~`10.237.128.101 s3.seagate.com sts.seagate.com iam.seagate.com eosnode-1`~~ . 


~~`#172.19.10.102 eosnode-1-data`~~ . 

## Verify default gateway for VM.
```
#[root@eosnode-1 ees-prvsnr]# ip route | grep default
default via 10.237.128.1 dev ens33
```
If not present, add using command:
$ `route add default gw 10.237.128.1 dev ens33`

## Check hostname
Check if the hostname matches the hostname in command:  
$ `hostname -f`
If the hostname doesn't match the expected one, modify it using command:  
$ `hostnamectl set-hostname <fqdn>`  
E.g.  
$ `hostnamectl set-hostname eosnode-1.mero.colo.seagate.com`

## Check Minion_id
Check the `/etc/salt/minion_id` file for the SaltStack Minion ID.
This should be the same as one of the entries in **node_list** under `/opt/seagate/ees-prvsnr/pillar/components/cluster.sls`.
If the entry is found missing, update the file `/etc/salt/minion_id` with relevant minion ID.  
e.g  For single node cluster 
```
[root@eosnode-1 /]# cat /etc/salt/minion_id
eosnode-1
[root@eosnode-1 /]#
```
## Git clone latest Repo
```
#[root@eosnode-1 ]# cd /opt/seagate  
#rm -rf ees-prvsnr  
#[root@eosnode-1 seagate]# git clone ssh://git@gitlab.mero.colo.seagate.com:6022/eos/provisioner/ees-prvsnr.git  
```
Note:If you are facing below issue, then please follow below process to generate SSH key.
```[root@eosnode-1 opt]# git clone ssh://git@gitlab.mero.colo.seagate.com:6022/eos/provisioner/ees-prvsnr.git
Cloning into 'ees-prvsnr'...
The authenticity of host '[gitlab.mero.colo.seagate.com]:6022 ([10.230.167.155]:6022)' can't be established.
ECDSA key fingerprint is SHA256:Ljse9brJ+qWzUVZu3lFBH1lZb46+Zui2b6ctzBSyZeU.
ECDSA key fingerprint is MD5:1f:21:61:9d:52:9e:b1:27:28:98:4e:50:a9:e4:f7:1a.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '[gitlab.mero.colo.seagate.com]:6022,[10.230.167.155]:6022' (ECDSA) to the list of known hosts.
Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

### ssh-keygen and generate SSH key.
```
[root@eosnode-1 ~]# ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/root/.ssh/id_rsa): aditya
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in aditya.
Your public key has been saved in aditya.pub.
The key fingerprint is:
SHA256:4VsS3jouCPpdnxI5LrADKUDtCOEPV8u4V1oCLD5sx/8 root@eosnode-1
The key's randomart image is:
+---[RSA 2048]----+
|..o. .           |
|oo o= .          |
|=o=o + oo        |
|.*++. =o +       |
|o.oo.o .S o      |
|+ o ..+  =       |
|.o + ooo+        |
|. o.o.+E o       |
| ..... o+        |
+----[SHA256]-----+
```
### copy public key and add into GitLAB.
```
[root@eosnode-1 .ssh]# cat id_rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC30TKicE7kxb5z7aZStagCHZnURuk08ynSjk4W9HQznmqnvdq2yV6fIXkp266nO7yCLjFNbgKslxBuX75vuTzBxzXE+nDfcPVj39EuaH04ciuP+HqHUtpuAuvGUzI+X+xuzuhLw/o3VqKtAKzHUfeMcN/+QWT7XTmA+HSkHxFKJEvhWCLTiL0nLhC1s6BJfmp+anxc0DQpcUIFck2jMQYrXdyKaGGeRQmBm8ftmtQYfi4bjLZ70hhkcnQYug5rct6brQ+E1EO9zdelvin2yu/OWFj6mFap2J/HH5dZETVovGewpn3i+3AJm3XGZIUz++XJuOQ4XRU0LwAXu6GzUz0Z root@eosnode-1
```
### Access GitLab- http://gitlab.mero.colo.seagate.com and navigate to Settings-> SSH keys.
![image](uploads/9c5031085324055a32dbe2e7e05b1130/image.png)

### Copy SSH key generated and click on 'ADD key'.


# Git checkout - switch required branch or build tag
For tagged builds:
```
[root@eosnode-1 ~]# cd ees-prvsnr/
#[root@eosnode-1 ees-prvsnr]# git fetch origin --prune
#[root@eosnode-1 ees-prvsnr]# git checkout -B ees1.0.0-PI.2-sprint8 tags/ees1.0.0-PI.2-sprint8
Switched to a new branch 'ees1.0.0-PI.2-sprint8'
```
# Edit cluster.sls file and update gateway, Preferred data and Mgmt interface.
```
[root@eosnode-1 ~]# cat /opt/seagate/ees-prvsnr/pillar/components/cluster.sls
cluster:
  type: single                      # single/ees/ecs
  node_list:                        # List of nodes to be managed as part of this cluster
    - eosnode-1                     # minion ID for node-1
    # - eosnode-2                     # minion ID for node-2
  eosnode-1:                        # minion ID for node-1. Should match one from node_list above.
    fqdn: eosnode-1
    is_primary: true
    network:
      mgmt_if: ens33                # Management network interfaces for bonding
      data_if: ens33                # Management network interfaces for bonding
      gateway_ip: 10.237.128.1
    storage:
      metadata_device:              # Device for /var/mero and possibly SWAP
        - dev/sdb
        #- /dev/disk/by-path/pci-0000:00:16.0-sas-phy0-lun-0
      data_devices:                 # Data device/LUN from storage enclosure
        - /dev/sdc
        #- /dev/disk/by-path/pci-0000:00:16.0-sas-phy1-lun-0
  eosnode-2:                        # minion ID for node-2. Should match one from node_list above.
    fqdn: eosnode-2
    is_primary: false
    network:
      mgmt_if: mgmt0                # Management network interfaces for bonding
      data_if: data0                # Management network interfaces for bonding
      gateway_ip: 10.0.2.2
    storage:
      metadata_device:              # Device for /var/mero and possibly SWAP
        - /dev/disk/by-path/pci-0000:00:16.0-sas-phy0-lun-0
        # - dev/sdb
      data_devices:                 # Data device/LUN from storage enclosure
        - /dev/disk/by-path/pci-0000:00:16.0-sas-phy1-lun-0
        # - /dev/sdc
  storage_enclosure:
    id: storage_node_1            # equivalent to fqdn for server node
    type: 5U84                    # Type of enclosure. E.g. 5U84/PODS
    controller:
      type: gallium               # Type of controller on storage node. E.g. gallium/indium/sati
      primary_mc:
        ip: 10.237.129.189
        port: 80
      secondary_mc:
        ip: 10.237.129.189
        port: 80
      user: manage
      password: Seagate123$


```
# Generate the required cluster configuration using configure-eos.py script
For tagged build:
```
[root@eosnode-1 ees-prvsnr]# /usr/bin/python3 ./utils/configure-eos.py release --release ees1.0.0-PI.1-sprint4
```

# Verify release.sls for Build tag and running salt-call highstate.
For tagged builds:
```
#[root@eosnode-1 ees-prvsnr]# cat pillar/components/release.sls
eos_release:
  target_build: ees1.0.0-PI.1-sprint4
```

For non tagged builds : e.g master/1198
```
[root@eosnode-1 ees-prvsnr]# cat /opt/seagate/ees-prvsnr/pillar/components/release.sls 
eos_release:
    target_build: ../master/1198
```

~~### Clear cache of VM~~  
~~`$ salt-call --local saltutil.clear_cache`~~  

### Need to change `vim /opt/seagate/ees-prvsnr/pillar/components/cluster.sls` file.  
```
If you are using single node use '  type: single                         # single/ees/ecs  
or  
If you are using 2-node use   type: ees                         # single/ees/ecs   
```

### Run salt-call highstate
```
 #  salt-call --local state.highstate
```
Output:
```
Summary for local
--------------
Succeeded: 121 (unchanged=2, changed=109)
Failed:      0
--------------
Total states run:     121
Total run time:   789.798 s

```
### Bootstrap the Cluster
```
$ salt-call --local state.apply components.post_setup
[root@eosnode-1 ~]# salt-call --local state.apply components.post_setup
local:
----------
          ID: Ensure halond running
    Function: service.running
        Name: halond
      Result: True
     Comment: The service halond is already running
     Started: 17:03:28.916054
    Duration: 46.739 ms
     Changes:
----------
          ID: Bootstrap mero
    Function: cmd.run
        Name: hctl mero bootstrap
      Result: True
     Comment: Command "hctl mero bootstrap" run
     Started: 17:03:28.966235
    Duration: 15599.363 ms
     Changes:
              ----------
              pid:
                  18234
              retcode:
                  0
              stderr:
                  Fri Aug 16 11:33:29 UTC 2019 pid://10.237.129.78:33248:0:8: Cluster command requested but no known EQ; trying specified nids anyway
                  Fri Aug 16 11:33:29 UTC 2019 pid://10.237.129.78:33248:0:8: This is HA.TrackingStation
                  Fri Aug 16 11:33:29 UTC 2019 pid://10.237.129.78:33248:0:9: Ignition on nid://10.237.129.78:33248:0 using [nid://10.237.129.78:9070:0] tracking stations.
                  Fri Aug 16 11:33:29 UTC 2019 pid://10.237.129.78:33248:0:9: Waiting for [nid://10.237.129.78:9070:0] to spawn and [] to complete startRS
                  Fri Aug 16 11:33:29 UTC 2019 pid://10.237.129.78:33248:0:9: Waiting for [] to spawn and [pid://10.237.129.78:9070:0:48] to complete startRS
                  Fri Aug 16 11:33:29 UTC 2019 pid://10.237.129.78:33248:0:9: New tracking station ignited: nid://10.237.129.78:33248:0
                  Fri Aug 16 11:33:29 UTC 2019 pid://10.237.129.78:33248:0:18: This is HA.Satellite
              stdout:
                  # Starting services
                  # Services for "eosnode-1"
                  Trying to start decision-log
                  Trying to start sspl
----------
          ID: Restart HAProxy
    Function: service.running
        Name: haproxy
      Result: True
     Comment: Service restarted
     Started: 17:03:44.606398
    Duration: 65.844 ms
     Changes:
              ----------
              haproxy:
                  True

Summary for local
------------
Succeeded: 3 (changed=2)
Failed:    0
------------
Total states run:     3
Total run time:  15.712 s
``` 

### Check cluster status
```
#hctl mero status
```
Output:
```
[root@eosnode-1 ~]# hctl mero status
Cluster disposition: ONLINE
  cluster info:
    SNS pool:   0x6f00000000000001:0x28 "default"
    DIX pool:   0x6f00000000000001:0x35
    profile:    0x7000000000000001:0x3d
    Filesystem stats:
      Total space:    10,737,418,240
      Free space:     10,737,418,240
      Total segments:    537,888,064
      Free segments:     537,732,152

Hosts:
  [   online] 0x6e00000000000001:0x6    eosnode-1
  [   online] 0x7200000000000001:0xa      10.237.129.150@tcp:12345:34:101 halon (RC)
  [   online] 0x7300000000000001:0xb        CST_HA
  [   online] 0x7300000000000001:0xc        CST_RMS
  [   online] 0x7200000000000001:0xd      10.237.129.150@tcp:12345:44:101 confd
  [   online] 0x7300000000000001:0xe        CST_CONFD
  [   online] 0x7300000000000001:0xf        CST_RMS (principal)
  [   online] 0x7200000000000001:0x10     10.237.129.150@tcp:12345:41:401 ioservice
  [   online] 0x7300000000000001:0x11       CST_RMS
  [   online] 0x7300000000000001:0x12       CST_IOS
  [   online] 0x7300000000000001:0x13       CST_SNS_REP
  [   online] 0x7300000000000001:0x14       CST_SNS_REB
  [   online] 0x7300000000000001:0x15       CST_ADDB2
  [   online] 0x7300000000000001:0x16       CST_CAS
  [   online] 0x7300000000000001:0x17       CST_ISCS
  [      N/A] 0x7200000000000001:0x18     10.237.129.150@tcp:12345:41:302 clovis-app
  [      N/A] 0x7300000000000001:0x19       CST_RMS
  [      N/A] 0x7200000000000001:0x1a     10.237.129.150@tcp:12345:41:303 clovis-app
  [      N/A] 0x7300000000000001:0x1b       CST_RMS
  [      N/A] 0x7200000000000001:0x1c     10.237.129.150@tcp:12345:41:304 clovis-app
  [      N/A] 0x7300000000000001:0x1d       CST_RMS
  [      N/A] 0x7200000000000001:0x1e     10.237.129.150@tcp:12345:41:305 clovis-app
  [      N/A] 0x7300000000000001:0x1f       CST_RMS
  [   online] 0x7200000000000001:0x20     10.237.129.150@tcp:12345:41:306 s3server
  [   online] 0x7300000000000001:0x21       CST_RMS
  [   online] 0x7200000000000001:0x22     10.237.129.150@tcp:12345:41:307 s3server
  [   online] 0x7300000000000001:0x23       CST_RMS
  [   online] 0x7200000000000001:0x24     10.237.129.150@tcp:12345:41:308 s3server
  [   online] 0x7300000000000001:0x25       CST_RMS
  [   online] 0x7200000000000001:0x26     10.237.129.150@tcp:12345:41:309 s3server
  [   online] 0x7300000000000001:0x27       CST_RMS
[root@eosnode-1 ~]#
```

# Install s3iamcli, aws client and s3cmd clients
```
#salt-call --local state.apply components.s3clients  
```
**Note:** currently s3iamcli createacccount fails due to python dependency


### Python linking to run s3iamcli commands

```
cd /bin
ll pyth*
rm  /bin/python3
ln -s /bin/python3.4 /bin/python3
```
PS :: Python version linking is a workaround .

### Restart of services
```
# systemctl restart s3authserver
# systemctl restart haproxy
```


### S3 account creation using s3iamcli    
```
#   s3iamcli createaccount -n s3user -e s3user@seagate.com
````
### Modify AWS and S3cfg configs with access key and secret key.

### S3 sanity test
Please find s3 sanity test at http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/Sanity-Testing#s3-sanity-testing


# Known issues and FAQ
http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Provisioner-FAQ

Note: Please refer release notes shared by DEV team for known issues.
