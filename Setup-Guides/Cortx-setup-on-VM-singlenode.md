## Setup Cortx on single node setup (VM)  

**NOTE:** These steps for deploying cortx stack on single node VM without HA
1. Ensure below Prerequisites are met.
	* Ensure that `hostname -f` returns **long hostname** (FQDN) e.g. ssc-vm-XXXX.colo.seagate.com & **NOT** ssc-vm-XXXX  
    Use `hostnamectl set-hostname <fqdn>` command to change it. Check is incorporated to `cortx-prereqs.sh`
	* Ensure that VMs have four interfaces with ip assinged 
	Ex: lo, eth0, eth1 and eth2
	* Run cortx-prereqs script   
    ```
      curl https://raw.githubusercontent.com/Seagate/cortx-prvsnr/dev/cli/src/cortx-prereqs.sh?token=APVYY2IAXQZWNGDSUREAEWK7DAYGC -o cortx-prereqs.sh
      chmod a+x cortx-prereqs.sh
      ./cortx-prereqs.sh --disable-sub-mgr
    ```  
1. Install Provisioner CLI rpm (**cortx/provisioner-cli**) from from the cortx release repo :
    Packages are available here: http://cortx-storage.colo.seagate.com/releases/cortx/integration/centos-7.7.1908  
    select the build# directory from this link.  
    **Note**: packages can update in the middle of manual provisioning leading to different packages installed on cluster nodes. Consider numbered builds as possible option.

    **NOTE**: Following command will install latest cortx-prvsnr-cli rpm:  
    ```
    BUILD_NUMBER=$(curl -s http://cortx-storage.colo.seagate.com/releases/cortx/github/release/rhel-7.7.1908/| grep -o -E 'href="([^"#]+)"' | cut -d'"' -f2 | sort -gr | head -1 | cut -d/ -f1)

    yum install -y yum-utils  
    yum-config-manager --add-repo "http://cortx-storage.colo.seagate.com/releases/cortx/github/release/rhel-7.7.1908/${BUILD_NUMBER}/prod/"  
    yum install -y cortx-prvsnr-cli --nogpgcheck
    rm -rf /etc/yum.repos.d/cortx-storage*
    yum clean all
    rm -rf /var/cache/yum/
    ```  

1. Execute setup-provisioner script      
    - **Ensure that the long hostname is set**
    * Setup provisioner using command  
      $ `sh /opt/seagate/cortx/provisioner/cli/setup-provisioner [--salt-master=<fqdn of node>] -S <URL to latest build>`  
    E.g. to install build **latest** run:  
      ```
      BUILD_NUMBER=$(curl -s http://cortx-storage.colo.seagate.com/releases/cortx/github/release/rhel-7.7.1908/| grep -o -E 'href="([^"#]+)"' | cut -d'"' -f2 | sort -gr | head -1 | cut -d/ -f1)
      sh /opt/seagate/cortx/provisioner/cli/setup-provisioner -S http://cortx-storage.colo.seagate.com/releases/cortx/github/release/rhel-7.7.1908/${BUILD_NUMBER}/prod  
      ```
  **Use below command until the changes pushed.**   
  $ `sh /opt/seagate/cortx/provisioner/cli/setup-provisioner -S --salt-master=ssc-vm-xxxx.colo.seagate.com --repo-src=gitlab VM-fixes`   
1.  Prepare the Cortx deployment configuration file: **cluster.sls**
	`/opt/seagate/cortx/provisioner/pillar/components/cluster.sls`  
   Above file needs to be updated with cluster details, e.g. network interface names for mgmt and data channels details etc. 
      *  Identify the network interfaces to be used for mgmt and data channels.  
         For data channel, We should use eth1 and eth2.
         For mgmt channel, We should use eth0.
      *  Update this network details under network section for both the nodes in cluster.sls 
      *  Update storage devices with respect to `lsblk` result.   e.g. `/dev/vdb` and `/dev/vdc` instead of `/dev/sdb` and `/dev/sdc`
          
         **NOTE**: Update only the fields shown with <-----  
         **NOTE**: Use documents from [required documents](#required-documents) section to determine parameters for your cluster.  
         **NOTE**: For LCO lab nodes all other IP addresses may be **kept** `null` - DHCP will be used to assign addresses.  
         $ `vi /opt/seagate/cortx/provisioner/pillar/components/cluster.sls`
         ```
         cluster:
		   cluster_ip:                         # Cluster IP for HAProxy
		   pvt_data_nw_addr: 192.168.0.0
		   mgmt_vip:                           # Management VIP for CSM
		   search_domains:                     # Do not update
		   dns_servers:                        # Do not update
		   type: single                        # single/dual/3_node/generic
		   node_list:
		   	 - srvnode-1
		   srvnode-1:
		   	 hostname: ssc-vm-xxxx-colo.seagate.com  # setup-provisioner fills this
		   	 is_primary: true
		   	 bmc:
		   	 ip: <BMC_IP>		   <--- Autoupdates, so change only if requried
		   	 user: <BMC_User>	   <--- Update with BMC User if required
		   	 secret: <BMC_Secret>	   <--- Update with BMC Password if required
		   	 network:
		   	 mgmt_nw:                        # Management network interfaces
		   	   iface:
		   		 - eth0		   <--------- Provide interface identified for mgmt network(eth0). 
		   	   ipaddr:                       # DHCP is assumed if left blank
		   		 netmask: 255.255.0.0
		   	data_nw:                        # Data network interfaces
		   	  iface:
		   		- eth1       <--------- first data network interface name (eth1)
		   		- eth2       <--------- second data network interface name (eth2)
		      ipaddr:                       # DHCP is assumed if left blank
		   	  netmask: 255.255.0.0
		   	  pvt_ip_addr: 192.168.0.1      <--------- Remove this pvt_ip_addr value
		   	  roaming_ip: 192.168.0.3       <--------- Remove this roaming_ip value 
		   	gateway_ip:                     # Gateway IP of network. Not requried for DHCP.
		   	storage:
		   	  metadata_device:                # Device for /var/mero and possibly SWAP
		   	    - /dev/sdb                  <--------- Update wrt lsblk e.g. /dev/vdb
		   	  data_devices:                   # Data device/LUN from storage enclosure
		   	    - /dev/sdc                  <--------- Update wrt lsblk e.g. /dev/vdc
         ```
         **NOTE**: No roaming_ip is needed as HA is not being deployed   
         **NOTE**: Since deploying on VMs, No need to update `storage_enclosure.sls`   
         **NOTE**: Values above should be based on target primary/secondary node and leave any other values intact. Failing to provide these details correctly  may result in cluster deployment failure.  
   save and close the cluster.sls file  

1. Prepare the s3server file: **s3server.sls**
   `/opt/seagate/cortx/provisioner/pillar/components/s3server.sls`
	```
	s3server:
    version:
        s3server: latest
        s3iamcli: latest
    no_of_inst: 11                 <---------- Change this instant value 2 from 11
	```
1.  Prepare the release file: **release.sls**
	`/opt/seagate/cortx/provisioner/pillar/components/release.sls`
	```
	cortx_release:
    target_build: VM-fixes         <---------- If require change this target_build to custom build 
				ex: http://cortx-storage.colo.seagate.com/releases/cortx/integration/centos-7.7.1908/1791/
    update:
        base_dir: /opt/seagate/cortx/updates
        repos: {}  # dictionary with (release, source) pairs,
                   # source should be either an url (starts with 'http://' or 'https://')
                   # or one of special values: 'dir', 'iso'
	```
1.  Deploy the Cortx cluster components and bootstrap the cluster. 
    * [ ] Ensure that hostname in /opt/seagate/cortx/provisioner/pillar/components/cluster.sls are FQDN
      ```
      [root@<hostname_node_1> components]# grep -i hostname /opt/seagate/cortx/provisioner/pillar/components/cluster.sls
        hostname: <FQDN_node_1>
      [root@<hostname_node_1> components]# 
      ```
    - Run deploy  
    if you want install full cortx-stack use below command   
    $ `sh /opt/seagate/cortx/provisioner/cli/src/deploy-vm -S`   
    if you want install io-states only then use below command   
    $ `sh /opt/seagate/cortx/provisioner/cli/src/deploy-vm -S –system-states --prereq-states --iopath-states`      
    `--iopath-states` will install `[motr, s3server and hare]`  
    `--ctrlpath-states` will install `[sspl, csm and uds]`  
    Apply only `--ctrlpath-states` is not supported, Since `--ctrlpath-states` are dependent with `--iopath-states`   
    **NOTE:** This will take some time to run, please be patient.
