[[_TOC_]]

# Storage Enclosure Configuration

1. Make sure the Storage is configured with required number of Disk pools, Volumes and Mapped to server nodes.
   
   Refer this document for details -
   https://docs.google.com/document/d/1opC6jlu07PWLTAMw6QBWslmH_QNTdjAehNGsRDAwIN8/edit#heading=h.j01sdtgq5w0l

# Single Node Setup
1. Install a vanilla OS for Centos 7.7.1908 release & log in to it.
2. Install Provisioner CLI rpm (eos-prvsnr-cli)from from the eos release repo:   
   http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/centos-7.7.1908/provisioner/last_successful   
   e.g.  
    $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/centos-7.7.1908/provisioner/last_successful/eos-prvsnr-cli-1.0.0-26_git1d0511b_el7.x86_64.rpm`  
   **NOTE:** replace rpm with appropriate rpm file in above command.
3. Change directory to **/opt/seagate/eos-prvsnr/cli**  
    $ `cd /opt/seagate/eos-prvsnr/cli`
4. Execute setup-provisioner script  
                                                          
    $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -S`  
    **NOTE:** Check --help option in setup-provisioner for detailed usage information 
    
    4.1. Confirm whether the setup-provisioner has established the master-minion communication successfully:   
         ```
           $ salt eosnode-1 test.ping` 
           eosnode-1:
              True
         ```
         It should return True for eosnode-1 as shown above. If it didn't, follow the step 4.2 below else jump on to step 5
  
    4.2. If setup_provisioner couldn't establish the master-minion configuration   
         **Check if the firewall is disabled**  
         $ `systemctl status firewalld`                                                                                        
         If it is inactive start the firewalld service   
         $ `systemctl start firewalld`  
         
         **Open firewall port for Salt**       
         $ `firewall-cmd --zone=public --add-port=4505-4506/tcp --permanent`   
         $ `firewall-cmd --reload`  
         
         *Restart salt master and minion services*  
         $ `systemctl restart salt-minion`    
         $ `systemctl restart salt-master`    

         **Check if the salt master minion configuration is established now**
         ```
           $ salt eosnode-1 test.ping` 
           eosnode-1:
              True
         ```
5. Provide the EOS deployment configuration details in ***cluster.sls*** file  
    e.g. hostname of eosnode, network interface for mgmt and data channels, disks for EOSCore, storage enclosure details etc.  
    * **Get disks to be used** Check which devices are attached to the system                                                                                        
    $ `lsblk`                 
    **NOTE:** Identify the disks to be used for metadata (/var/mero & SWAP) and for data storage and provide it in the cluster.sls  
    * Check network interfaces                                                                                                              
    $ `ifconfig -a`
    **NOTE:** Identify the network interfaces to be used for mgmt and data channels  
    * Update cluster.sls to provide above details.
    **NOTE:** If above details are not provided correctly the cluster deployment might fail.
    $ `vi /opt/seagate/eos-prvsnr/pillar/components/cluster.sls`  
    **NOTE**: The reference template for single node can be seen at: `/opt/seagate/eos-prvsnr/pillar/components/samples/singlenode.cluster.sls`.  
    
    Modify following contents of the file:
    ```
    fqdn: <fqdn of the eos node>
    network:
        gateway_ip: 10.0.2.2
        data_if: <NIC for Management Interface>
        mgmt_if: <NIC for Data Interface>
    storage:
        data_devices:
        - <Data device 1 path>
        - <Data device 2 path>
        - <Data device n path>
        metadata_device:
        - <Metadata device path>
    storage_enclosure:
      controller:
        user: user
        password: passwd
        primary_mc:
          ip: <update to controller#1 IP>
          port: 80
        secondary_mc:
          ip: <update to controller#2 IP>
          port: 80
    ```
    _NOTE: Values above should be based on target primary/secondary node and leave any other values intact_  
    
6. Deploy Cluster using script `deploy-eos`  
$ `sh /opt/seagate/eos-prvsnr/cli/deploy-eos`

7. Bootstrap Cluster using script `bootstrap-eos`  
$ `sh /opt/seagate/eos-prvsnr/cli/bootstrap-eos`

# Dual Node Setup 
1. Identify the Primary node for setup  
2. Install CLI rpm from http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/centos-7.7.1908/provisioner/last_successful/. E.g.  
    $ `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/centos-7.7.1908/provisioner/last_successful/eos-prvsnr-cli-1.0.0-26_git1d0511b_el7.x86_64.rpm`
3. Change directory to **/opt/seagate/eos-prvsnr/cli**  
    $ `cd /opt/seagate/eos-prvsnr/cli`
4. Establish ssh passwordless communication between the nodes                                                      
    On node1:                                                   
    $ `ssh-keygen`                                                                                           
    $ `ssh-copy-id <node2>`                                                                                 
    On node2:                                                   
    $ `ssh-keygen`                                                                                           
    $ `ssh-copy-id <node1>`                                                                                 

5. Prepare ssh_config_file and ensure that it works for ssh tool (Since you are already on Node1 its specification is not required in the ssh-config file) where <node2>  is  any name that Node1 can reach (might be an IP, short domain, fqdn)                                                            
    Path: /opt/seagate/eos-prvsnr/cli                                                                              
    $ `cat ./ssh_config_file`                                                                                       
      ```                                                                                   
       Host eosnode-2                                                                                          
          HostName <node2>
          User root
          UserKnownHostsFile /dev/null
          StrictHostKeyChecking no
          IdentityFile /root/.ssh/id_rsa
          IdentitiesOnly yes
      ```
    $ `ssh -F ./ssh_config_file <node2>`
6. Execute setup-provisioner script  
    * Check --help option in setup-provisioner for usage information                                                      
    $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner --help`    
    $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -F ./ssh_config_file -v`                            
    Note: if setup_provisioner couldn't establish the master-minion configuration, check if the firewall is    
          disabled, if so, enable it and open the ports required for salt
    * Check if firewall service is started, if not start the service                                               
    $ `systemctl status firewalld`                                                                                     
    $ `systemctl start firewalld`
    * Open firewall port for Salt  
    $ `firewall-cmd --zone=public --add-port=4505-4506/tcp --permanent`                                              
    $ `firewall-cmd --reload`

7. Update ***cluster.sls*** file (config pillar file for Salt provisioner)                                     
    * Check which devices are attached                                                                                         
    $ `lsblk`                                                                                                              
    * Check ethernet interface                                                                                                              
    $ `ifconfig -a`  
    $ `vi /opt/seagate/eos-prvsnr/pillar/components/cluster.sls`  
    **NOTE**: For reference use template for dual node `/opt/seagate/eos-prvsnr/pillar/components/sample/ees.cluster.sls`.  
    Modify the following contents of the file:
    ```
    fqdn: <primary node fqdn>
    network:
        gateway_ip: 10.0.2.2
        data_if: <NIC for Management Interface>
        mgmt_if: <NIC for Data Interface>
    storage:
        data_devices:
        - <Data device 1 path>
        - <Data device 2 path>
        - <Data device n path>
        metadata_device:
        - <Metadata device path>
    storage_enclosure:
      controller:
        user: user
        password: passwd
        primary_mc:
          ip: <update to controller#1 IP>
          port: 80
        secondary_mc:
          ip: <update to controller#2 IP>
          port: 80
    ```
     Example:                                                                                                 
    ```
    eosnode-1:
    hostname: eosnode-1
    is_primary: true
    network:
      mgmt_if: eth0                  # Management network interfaces for bonding
      data_if: eth0                  # Management network interfaces for bonding
      gateway_ip:                     # No Implementation
    storage:
      metadata_device:                # Device for /var/mero and possibly SWAP
        - /dev/sdb
      data_devices:                   # Data device/LUN from storage enclosure
        - /dev/sdc
    eosnode-2:
    hostname: eosnode-2
    is_primary: false
    network:
      mgmt_if: eth0                  # Management network interfaces for bonding
      data_if: eth0                  # Management network interfaces for bonding
      gateway_ip:                     # No Implementation
    storage:
      metadata_device:                # Device for /var/mero and possibly SWAP
        - /dev/sdb
      data_devices:                   # Data device/LUN from storage enclosure
        - /dev/sdc
    storage_enclosure:
    id: storage_node_1            # equivalent to fqdn for server node
    type: 5U84                    # Type of enclosure. E.g. 5U84/PODS
    controller:
      type: gallium               # Type of controller on storage node. E.g. gallium/indium/sati
      primary_mc:
        ip: 127.0.0.1
        port: 8090
      secondary_mc:
        ip: 127.0.0.1
        port: 8090
      user: user
      password: 'passwd'
    ```
    _NOTE: Values above should be based on target primary/secondary node and leave any other values intact_  
    
8. Deploy Cluster using script `deploy-eos`  
$ `sh /opt/seagate/eos-prvsnr/cli/deploy-eos`

9. Bootstrap Cluster using script `bootstrap-eos`  
$ `sh /opt/seagate/eos-prvsnr/cli/bootstrap-eos`


CLI Help   
http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guides/CLI
 
References
SSH Config File
  Sample file:   
  ```
  Host eosnode-1
    HostName <EOSNODE-1-HOSTNAME-OR-IP-1>
    User root
    UserKnownHostsFile /dev/null
    StrictHostKeyChecking no
    IdentityFile <PATH-TO-SSH-KEY>
    IdentitiesOnly yes

  Host eosnode-2
    HostName <EOSNODE-2-HOSTNAME-OR-IP>
    User root
    UserKnownHostsFile /dev/null
    StrictHostKeyChecking no
    IdentityFile <PATH-TO-SSH-KEY>
    IdentitiesOnly yes
  ```