[[_TOC_]]

** Follow below steps for manually upgrading the build on Hardware setups **

It involves -
*   Uninstall of existing build (teardown of all the components)
*   Install new build ( Same process as we perform on OVA VM setups)

# Prerequisite

Make sure network interface used for data has IP assigned to it and its pinging. (Assign private IP if its not assigned)

example:
```
4: enp24s0f0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP group default qlen 1000
    link/ether ec:0d:9a:c1:53:64 brd ff:ff:ff:ff:ff:ff
    inet 192.168.60.5/24 brd 192.168.60.255 scope global noprefixroute enp24s0f0
       valid_lft forever preferred_lft forever
    inet6 fe80::41c6:bf93:741b:cb1d/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

If your requirement is to setup bonded interface then refer section for creating bond `LACP bonding` in - http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/Mellanox-MLAG-and-LACP-configuration

Example :
```
6: bond0: <BROADCAST,MULTICAST,MASTER,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether ec:0d:9a:c1:51:34 brd ff:ff:ff:ff:ff:ff
    inet 100.1.1.3/24 brd 100.1.1.255 scope global bond0
       valid_lft forever preferred_lft forever
    inet6 fe80::ee0d:9aff:fec1:5134/64 scope link
       valid_lft forever preferred_lft forever
```
 
**EES Node Upgrade**

Step1: 
# Uninstall Existing build (teardown of all the components)

1. Stop mero cluster

   `hctl mero stop`     # if Hare is installed:   `hctl shutdown`

2. On both nodes in case of Dual node setup

    Mero cleanup

   `systemctl start mero-cleanup  `

    halon cleanup  # This step is not required if Hare is installed

   `systemctl start halon-cleanup`

3. stop all services one by one
   ```
   systemctl stop halond              # Not required if Hare is installed
   systemctl stop haproxy
   systemctl stop s3authserver
   systemctl stop slapd
   systemctl stop lnet  
   systemctl stop mero-kernel
   systemctl stop sspl-ll
   ```
4. teardown of all components :

   for single node setup
   ```
   salt 'eosnode-1' state.apply components.s3server.teardown
   salt 'eosnode-1' state.apply components.ha.haproxy.teardown
   salt 'eosnode-1' state.apply components.misc.openldap.teardown
   salt 'eosnode-1' state.apply components.misc.build_ssl_cert_rpms.teardown
   salt 'eosnode-1' state.apply components.halon.teardown  # if Hare is installed: salt 'eosnode-1' state.apply components.hare.teardown
   salt 'eosnode-1' state.apply components.eoscore.teardown
   salt 'eosnode-1' state.apply components.sspl.teardown
   salt 'eosnode-1' state.apply components.system.teardown

    ```
    For dual node setup 
   
    On Primary Node, Check if Client (key) entry is also added using `salt-key -L`, If its added, reject it

    Check Client key

     ```
     [root@eosnode-1 ees-prvsnr]# salt-key
      Accepted Keys:
      eesclient
      eosnode-1
      eosnode-2
      Denied Keys:
      Unaccepted Keys:
      Rejected Keys:
      [root@eosnode-1 ees-prvsnr]#
      ```
      Reject Client key 
      ```
      [root@eosnode-1 ees-prvsnr]# salt-key  -r eesclient --include-accepted
      The following keys are going to be rejected:
      Accepted Keys:
      eesclient
      Proceed? [n/Y] y
      Key for minion eesclient rejected.
      [root@eosnode-1 ees-prvsnr]#
      ```
   Run below commands on Primary Node
   ```
   salt '*' state.apply components.s3client.teardown
   salt '*' state.apply components.s3server.teardown
   salt '*' state.apply components.ha.haproxy.teardown
   salt '*' state.apply components.misc.openldap.teardown
   salt '*' state.apply components.misc.build_ssl_cert_rpms.teardown
   salt '*' state.apply components.halon.teardown      # if Hare is installed: salt '*' state.apply components.hare.teardown 
   salt '*' state.apply components.eoscore.teardown
   salt '*' state.apply components.sspl.teardown
   salt '*' state.apply components.system.teardown
   ```

5. Verify /var/mero partition. It should be empty, no files related to s3server (s3*) or mero (m0*)
   if they are lying there, remove all directories/files

6. copy existing cluster.sls to some temp location e.g : /tmp/cluster.sls

7. Remove /opt/segate/ees-prvsnr directory

8. Make sure `lnet` service is not present on both the hosts. If it's in failed state, Stop the service and reboot the host.

Step 2 : 
# Install new build ( Same process as we perform on OVA VM setups)

**Prerequisites for Dual node :**
 
*  Passwordless SSH configured on both the nodes
*  Makes sure that `firewalld` is disabled on both the nodes.


Follow steps from quick start guide for new build installation.

http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Setup-Guides/QuickStart-Guide

OR 

Use below steps

1. Copy/clone latest build at /opt/seagate/ location or use provisioner RPMs for installation. (on both the nodes in case of Dual node setup)

  Provisioning RPM installation 
  ```
  cd /opt/seagate/
 yum install http://ci-storage.mero.colo.seagate.com/releases/eos/ees1.0.0-PI.4-sprint12/eos-prvsnr-1.0.0-202_git9b1f15a_el7.x86_64.rpm
  
  cd /opt/seagate/eos-prvsnr/cli

  For single node
  $ sh ./setup-provisioner -S

  For dual node (Needs appropriate changes to ssh_config file)
  $ sh ./setup-provisioner -F <path to ssh_config_file>
  ```
Note : if setup-provisioner is failing with below error   
  ```
  failure: repodata/repomd.xml from provisioner: [Errno 256] No more mirrors to try.
   http://ci-storage.mero.colo.seagate.com/releases/eos/integration/last_successful/repodata/repomd.xml: [Errno 14] HTTP Error 
  404 - Not Found
  ```  
  git clone provisioner and update release.sls as below
  ```
  [root@eosnode-1 ~]# git clone ssh://git@gitlab.mero.colo.seagate.com:6022/eos/provisioner/ees-prvsnr.git

  [root@eosnode-1 ~]# cat /opt/seagate/ees-prvsnr/pillar/components/release.sls
    eos_release:
    target_build: integration/centos-7.5.1804/691
  [root@eosnode-1 ~]#
  ```  
       
2. Update cluster.sls / copy from the temp location kept while uninstalling the stack on Primary node.

3. Update release tag in release.sls to latest build. (on both the nodes in case of Dual node setup)

4. Make sure rsyslog rpm is installed on your system. If not run `yum install rsyslog` to install it.
   ```
    [root@eosnode-1 cli]# rpm -qa | grep rsys
     rsyslog-8.24.0-16.el7.x86_64
    [root@eosnode-1 cli]#
   ```

5. Follow below steps for component installation

   For single node setup
   ```
   salt 'eosnode-1' state.apply components.system
   salt 'eosnode-1' state.apply components.system.storage               
   salt 'eosnode-1' state.apply components.sspl
   salt 'eosnode-1' state.apply components.eoscore
   salt 'eosnode-1' state.apply components.misc.build_ssl_cert_rpms
   salt 'eosnode-1' state.apply components.ha.haproxy
   salt 'eosnode-1' state.apply components.misc.openldap
   salt 'eosnode-1' state.apply components.s3server
   salt 'eosnode-1' state.apply components.hare
   salt 'eosnode-1' state.apply components.post_setup
   ```
   Note: If you face multilib version error while installing SSPL, refer bottom section to resolve the issue.
    For dual node :
    
    ```
    salt '*' state.apply components.system
    salt '*' state.apply components.system.storage
    salt '*' state.apply components.sspl  
    salt '*' state.apply components.eoscore
    salt 'eosnode-1' state.apply components.misc.build_ssl_cert_rpms
    salt 'eosnode-2' state.apply components.misc.build_ssl_cert_rpms
    salt '*' state.apply components.ha.haproxy
    salt '*' state.apply components.misc.openldap
    salt '*' state.apply components.s3server
    salt '*' state.apply components.hare
    ```
   **Note:** Make sure `lnet` service is up and running using `systemctl status lnet`. Start manually if not started automatically. 
In case it remains in `failed` state, Stop the service and reboot both the nodes. It should be up after reboot.

    Bootstrap the Cluster
    ```
    salt 'eosnode-1' state.apply components.post_setup
    ```

5. Check cluster status

   `hctl status`


   ```
    [root@sm20-r22 ~]# hctl status
    Profile: 0x7000000000000001:0x59
    Data Pools:
    0x6f00000000000001:0x5a
    Services:
    sm20-r22  (RC)
    [started   ] hax                  0x7200000000000001:0x6         172.19.22.20@o2ib:12345:1:1
    [started   ] confd                0x7200000000000001:0x9         172.19.22.20@o2ib:12345:2:1
    [started   ] ioservice            0x7200000000000001:0xc         172.19.22.20@o2ib:12345:2:2
    [started   ] s3server             0x7200000000000001:0x22        172.19.22.20@o2ib:12345:3:1
    [started   ] s3server             0x7200000000000001:0x25        172.19.22.20@o2ib:12345:3:2
    [started   ] s3server             0x7200000000000001:0x28        172.19.22.20@o2ib:12345:3:3
    [started   ] s3server             0x7200000000000001:0x2b        172.19.22.20@o2ib:12345:3:4
    sm21-r22
    [started   ] hax                  0x7200000000000001:0x31        172.19.22.21@o2ib:12345:1:1
    [started   ] confd                0x7200000000000001:0x34        172.19.22.21@o2ib:12345:2:1
    [started   ] ioservice            0x7200000000000001:0x37        172.19.22.21@o2ib:12345:2:2
    [started   ] s3server             0x7200000000000001:0x4d        172.19.22.21@o2ib:12345:3:1
    [started   ] s3server             0x7200000000000001:0x50        172.19.22.21@o2ib:12345:3:2
    [started   ] s3server             0x7200000000000001:0x53        172.19.22.21@o2ib:12345:3:3
    [started   ] s3server             0x7200000000000001:0x56        172.19.22.21@o2ib:12345:3:4
   ```

**Upgrade Client**
    
1. Uninstall Client 
    `salt-call state.apply components.s3client.teardown`
2. Add Client key on Primary Node 
   ```
   [root@eosnode-1 components]# salt-key -A -y --include-rejected
   The following keys are going to be accepted:
   Rejected Keys:
   eesclient
   Key for minion eesclient accepted.
   [root@eosnode-1 components]# salt-key -L
   Accepted Keys:
   eesclient
   eosnode-1
   eosnode-2
   ```
3.  Download latest build and switch to required build branch tag.
    ```
    cd /opt/seagate/
    rm -rf ees-prvsnr/
    git clone ssh://git@gitlab.mero.colo.seagate.com:6022/eos/provisioner/ees-prvsnr.git
    git checkout -B ees1.0.0-PI.3-sprint9 tags/ees1.0.0-PI.3-sprint9
    ``` 
4.  modify s3client.sls  - update fqdn and ip paramaters, for other default values are fine.
    ```
    [root@eesclient components]# cat s3client.sls
    s3client:
       s3server:
         fqdn: eosnode-1-data
         ip: 10.237.66.38        # Optional if FQDN is under DNS
    access_key: 2lB1wnQKSw2gehG68SzHwA
    secret_key: Z/xFyapiUnfUBGAXsK+DdJbrQEEyyTie5+uOylO0
    region: US
    output: text      # json/text/table
    s3endpoint: s3.seagate.com
    ```
5. Install s3 client
    Run ` salt-call state.apply components.s3clients `
6. Update /root/.s3cfg  and /root/.aws/credentials files with correct Access and Secret key from above command output 
7. Run create bucket, list bucket commands to verify client operations.

** Multilib version error while installing SSPL**
Follow below steps to resolve this.
```
yum history rollback 1
yum install http://ci-storage.mero.colo.seagate.com/releases/eos/integration/419/eos-prvsnr-cli-1.0.0-191_gitb725b60_el7.x86_64.rpm
cd /etc/yum.repos.d/
mv  saltstack.repo sspl.repo sspl_uploads.repo /tmp/
cd eos-prvsnr/
./setup-provisioner  -S
update cluster.sls and release.sls 
salt-call state.apply components.system
salt-call state.apply components.sspl
salt 'eosnode-1' state.apply components.misc.build_ssl_cert_rpms
salt 'eosnode-1' state.apply components.ha.haproxy
salt 'eosnode-1' state.apply components.misc.openldap
salt 'eosnode-1' state.apply components.s3server
salt 'eosnode-1' state.apply components.hare
salt 'eosnode-1' state.apply components.post_setup
hctl status
```