[[_TOC_]]

# Reference video
https://drive.google.com/file/d/1Qjjl4u5CEu40Y515Wmm6ehd0vsRDQ7wb/view?ts=5d9abb6f


# Setup Steps
**1. Prepare 2 nodes with Centos7.5.1804 image.**

  Refer [this guide](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guide-for-Provisioning-EES-stack-using-OVA#deploy-ova-and-create-vm-on-esxi-host)


**2. Ensure the ssh passwordless login is setup amongst the two nodes.**

**3. Checkout the provisioner (ees-prvsnr) repository under /opt/seagate/**
  
Refer [this guide](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guide/Provisioner#clone-or-download-the-latest-ees-prvsnr-git-repository)

**4. run bootstrap.sh script to install salt.**

**5. Update the minion id of both nodes:**

      for each node check the file /etc/salt/minion_id
      update it with the respective host name.

**6. Go to /opt/seagate/ees-prvsnr/pillar/components/cluster.sls and make following changes:**

   1. Update cluster type to ees.
   2. update node_list with minion ids set in step 5 above.
   3. Update fqdn of the nodes.
   4. Update network interface names for management interface as well as data interface.
   5. update gateway ip address.

      Check default gateway using following command:

      ```
      # ip route | grep default
      default via 10.230.160.1 dev mgmt0
      ```

      If default gateway is not present, add using command:
      
      ```
      # route add default gw 10.230.160.1 dev mgmt0
      ```

   5. Provide data and metadata devices.
      
      Provide data and metadata volume paths in format of `/dev/disk/by-id/dm-name-mpath*`.

      Make sure that Data and Metadata list in Cluster.sls should have same size disks (not mixed sizes)
   6. For 2 node cluster one node has to be primary, so set primary to True for the node of your choice.
   7. Ignore the storage part if you are not using the storage controller.

   Here is the sample cluster.sls for the two node cluster
   
   ```
   [root@qb08n1-m06-vm7 ees-prvsnr]# cat pillar/components/cluster.sls
   cluster:
     type: ees                      # single/ees/ecs
     node_list:                        # List of nodes to be managed as part of this cluster
       - qb08n1-m06-vm7                     # minion ID for node-1
       - qb21n4-m05-vm6                     # minion ID for node-2
     qb08n1-m06-vm7:                        # minion ID for node-1. Should match one from node_list above.
       fqdn: qb08n1-m06-vm7
       is_primary: true
       network:
         mgmt_if: mgmt0                # Management network interfaces for bonding
         data_if: data0                # Management network interfaces for bonding
         gateway_ip: 10.230.160.1
       storage:
         metadata_device:              # Device for /var/mero and possibly SWAP
           - /dev/sdb
         data_devices:                 # Data device/LUN from storage enclosure
           - /dev/sdc
     qb21n4-m05-vm6:                        # minion ID for node-2. Should match one from node_list above.
       fqdn: qb21n4-m05-vm6
       is_primary: false
       network:
         mgmt_if: mgmt0                # Management network interfaces for bonding
         data_if: data0                # Management network interfaces for bonding
         gateway_ip: 10.230.160.1
       storage:
         metadata_device:              # Device for /var/mero and possibly SWAP
           - /dev/sdb
         data_devices:                 # Data device/LUN from storage enclosure
           - /dev/sdc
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

**7. Update target release in /opt/seagate/ees-prvsnr/pillar/components/release.sls**

   e.g. To install eos with PI-2 Sprint 6 build provide the value of target_build as follows:
   
   ```
   # cat pillar/components/release.sls
   eos_release:
     target_build: ees1.0.0-PI.2-sprint6

   ```
**8. Deploy eos packages from primary node:**

   Log in to primary node and run:
   salt <primary node fqdn> state.highstate
   e.g. for nodes mentioned in cluster.sls in step 6 above, node qb08n1-m06-vm7 is primary, so run:
   ```
   salt qb08n1-m06-vm7 state.highstate
   ```
   This will deploy all the eos packages on primary node.
   Now deploy eos packages on node-2 (qb21n4-m05-vm6 in this case )
   ```
   salt qb21n4-m05-vm6 state.highstate
   ```
 
   At this stage all of the eos packages are deployed on both the nodes and necessary services are started.

**9. Bootstrap the cluster:**

   Log in to the primary node:
   ```
   salt <second node fqdn> state.apply components.post_setup
   ```
   ```
   salt <primary node fqdn> state.apply components.post_setup
   ```
   Do note the sequence here, post_setup is run on second node first and then on the first node.
   e.g. For nodes mentioned in cluster.sls in step 6 above, run:
   ```
   salt qb21n4-m05-vm6 state.apply components.post_setup
   ```
   ```
   salt qb08n1-m06-vm7 state.apply components.post_setup
   ``` 
    
   Check the cluster status from primary node:
   ```
   hctl mero status
   ```
   
   See the output carefully and ensure the cluster desposition is shown as `ONLINE` and all the services are listed as 
   `online`

**10. Setup up s3 client**

   Once all the services are online you can start installation of s3 client.
   Please follow this guide for [s3client setup](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/Client-Setup) 