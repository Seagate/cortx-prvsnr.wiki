# Auto Deploy VM - Provisioner CLI Commands for Single and Dual node VM

`auto_deploy_vm` CLI command will setup Salt, Provisioner and deploy all components.

Salt configuration will have multi-master support to recover/replace a node, if failed. 

# Before You Start  

Checklist:
  - [ ]  Do you see the devices on execution of this command: lsblk ?  
  - [ ]  Do both the systems on your setup have valid hostnames, are the hostnames accessible: ping <hostname>?  
  - [ ]  Do you have IPs' assigned to all NICs eth0, eth1 and eth2?  
  
# Steps: Auto Deploy VM:  

1.  Run cortx-prereqs script on both nodes

    `curl https://raw.githubusercontent.com/Seagate/cortx-prvsnr/cortx-1.0/cli/src/cortx-prereqs.sh -o cortx-prereqs.sh; chmod a+x cortx-prereqs.sh; ./cortx-prereqs.sh --disable-sub-mgr -t <URL to Cortx R1 stack release repo>`

1.  Identify primary node and run below commands on primary node

    1.  Install git using yum
        ```  
        yum install git -y
        ```  
    1.  If you want to install build older than #270 (build < 270 ) then perform below step on both nodes:
        ```  
        yum install firewalld -y
        ```
        **NOTE** firewalld version should be **0.6.3-8.el7**
    1.  Set root user password on both nodes:
        ```  
        sudo passwd root
        ```
    1.  Install provisioner api  
        **Prod Environment**  
        ```  
        yum install -y yum-utils  
        yum-config-manager --add-repo "<URL to Cortx R1 stack release repo>/3rd_party/"
        yum install --nogpgcheck -y python3 python36-m2crypto salt salt-master salt-minion  
        yum-config-manager --add-repo "<URL to Cortx R1 stack release repo>/cortx_iso/"
        yum install --nogpgcheck -y python36-cortx-prvsnr  
        rm -rf /etc/yum.repos.d/*cortx_iso_.repo
        yum clean all
        rm -rf /var/cache/yum/
        ```  

        **Dev Environment**  
        `yum install -y python3`  
        `python3 -m venv venv_cortx`  
        `source venv_cortx/bin/activate`  

        For latest **main** branch:  
        `pip3 install -U git+https://github.com/Seagate/cortx-prvsnr@main#subdirectory=api/python`  
        Append `/usr/local/bin/` to path:  
        `export PATH=$PATH:/usr/local/bin/`  

    1.  Verify provisioner version (0.36.0 and above)
        ```
        $ provisioner --version
        ```
    
    1.  Create config.ini file to some location:   
        **IMPORTANT NOTE: Please check every details in this file correctly according to your node.**  
        **Verify interface names are correct as per your node**  

        Update required details in `~/config.ini` use sample config.ini 
        ```
        vi ~/config.ini
        ```
        **Sample config.ini for dual node VM**
        ```
        [storage_enclosure]
        type=other

        [srvnode-1]
        hostname=host1.localdomain
        network.data_nw.pvt_ip_addr=None
        network.data_nw.iface=eth1, eth2
        network.mgmt_nw.iface=eth0
        bmc.user=None
        bmc.secret=None

        [srvnode-2]
        hostname=host2.localdomain
        network.data_nw.pvt_ip_addr=None
        network.data_nw.iface=eth1, eth2
        network.mgmt_nw.iface=eth0
        bmc.secret=None
        bmc.user=None
        ```
        **NOTE** : `pvt_ip_addr, bmc_secret, bmc_user ` should be None for VM.

        **Sample config.ini for single node VM**
        ```
        [cluster]
        type=single

        [storage_enclosure]
        type=other

        [srvnode-1]
        hostname=host1.localdomain
        network.data_nw.pvt_ip_addr=None
        network.data_nw.iface=eth1, eth2
        network.mgmt_nw.iface=eth0
        bmc.user=None
        bmc.secret=None
        ```
        **NOTE** : `pvt_ip_addr, bmc_secret, bmc_user ` should be None for VM.

    1.  Run auto_deploy_vm provisioner cli command for **dual** node vm:
        **If using remote hosted repos**:  
        ```
        provisioner auto_deploy_vm --console-formatter full --logfile \
          --logfile-filename /var/log/seagate/provisioner/setup.log --source rpm \
          --config-path ~/config.ini --ha \
          --dist-type bundle \
          --target-build '<path to base url for hosted repo>' \
          srvnode-1:<fqdn:primary_hostname> \
          srvnode-2:<fqdn:secondary_hostname>
        ```
        Example:
        ```
        provisioner auto_deploy_vm srvnode-1:host1.localdomain srvnode-2:host2.localdomain \
        --logfile --logfile-filename /var/log/seagate/provisioner/setup.log --source rpm --config-path ~/config.ini \
        --ha --dist-type bundle --target-build <base_URL_from_Cortx_RE_team>
        ```

    1.  Run auto_deploy_vm provisioner cli command for **single** node vm:
        **If using remote hosted repos**:  
        ```
        provisioner auto_deploy_vm --console-formatter full --logfile \
          --logfile-filename /var/log/seagate/provisioner/setup.log --source rpm \
          --config-path ~/config.ini \
          --dist-type bundle \  
          --target-build '<path to base url for hosted repo>' \  
          srvnode-1:<fqdn:primary_hostname>
        ```
        Example:
        ```
        provisioner auto_deploy_vm \
        --logfile --logfile-filename /var/log/seagate/provisioner/setup.log --source rpm --config-path ~/config.ini \
        --dist-type bundle  srvnode-1:$(hostname -f) --target-build  <base_URL_from_Cortx_RE_team>
        ```    

        **NOTE** : 
        1. target-build should be link to base url for hosted 3rd_party and cortx_iso repos  
        
        2. For `--target_build` use builds from below url based on OS:  
        ```
        centos-7.8.2003: <build_url>/centos-7.8.2003/
        centos-7.7.1908: <build_url>/centos-7.7.1908/
        rhel-7.7.1908: <build_url>/rhel-7.7.1908/
        ```

        3. This command will ask for nodes password during initial cluster setup.
        
        4. For setting up a cluster of more than 3 nodes do append `--name <setup_profile_name>` to auto_deploy_vm command input parameters. 
 

    1.  Once auto_deploy_vm command is executed successfully, verify salt master setup on both nodes (setup verification checklist)
        ```
        salt '*' test.ping  
        salt "*" service.stop puppet
        salt "*" service.disable puppet
        salt '*' pillar.get release  
        salt '*' grains.get node_id  
        salt '*' grains.get cluster_id  
        salt '*' grains.get roles  
        ``` 
        
    2.  Verify cortx cluster status:  
        ```
        hctl status
        ```

# Deployment based on component groups:

If provisioner setup is completed and you want to deploy in stages based on component group

1. Deploy dual node vm using component groups

   1. system component group
      ```
      provisioner deploy_vm --states system
      ```
   2. prereq component group
      ```
      provisioner deploy_vm --states prereq
      ```
   3. sync component group
      ```
      provisioner deploy_vm --states sync
      ```
   4. iopath component group
      ```
      provisioner deploy_vm --states iopath
      ```
   5. controlpath component group
      ```
      provisioner deploy_dual --states controlpath
      ```
1. Deploy single node vm using component groups

   1. system component group
      ```
      provisioner deploy_vm --states system --setup-type single
      ```
   2. prereq component group
      ```
      provisioner deploy_vm --states prereq --setup-type single
      ```
   3. iopath component group
      ```
      provisioner deploy_vm --states iopath --setup-type single
      ```
   4. controlpath component group
      ```
      provisioner deploy_dual --states controlpath --setup-type single
      ```

## Known issues:  
1. Known Issue 19: [Known Issue 19: LVM issue - auto-deploy fails during provisioning of storage component (EOS-12289)](https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack#manual-fix-in-case-the-node-has-been-reimaged)
