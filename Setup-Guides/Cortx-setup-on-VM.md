## Setup Cortx on virtual machine:  

**NOTE:** These steps for deploying eos stack on VM without HA
1. Ensure below Prerequisites are met.
	* Ensure that `hostname -f` returns **long hostnames** (FQDNs) e.g. ssc-vm-c-XXX.colo.seagate.com & **NOT** ssc-vm-c-XXX  
    Use `hostnamectl set-hostname <fqdn>` command to change it. Check is incorporated to `eos-install-prereqs.sh`
	* Ensure that VMs have four interfaces with ip assinged 
	Ex: lo, eth0, eth1 and eth2
	* Run eos-eos-prereqs script  **on both nodes**  
  \# `curl http://ci-storage.mero.colo.seagate.com/releases/eos/uploads/prvsnr_uploads/eos-install-prereqs.sh | bash -s no-reboot`   
1. Install Provisioner CLI rpm (**eos-prvsnr-cli**) from from the eos release repo **on both nodes**:  
    Packages are available here: http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908  
    select the build# directory from this link.  
    **Note**: packages can update in the middle of manual provisioning leading to different packages installed on cluster nodes. Consider numbered builds as possible option.


    **NOTE**: Following command will install eos-provisioner-cli RPM from the build# **1791**

    \# `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1791/$(curl -s http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1791/|grep eos-prvsnr-cli-1.0.0| sed 's/<\/*[^>]*>//g'|cut -d' ' -f1)`     
    **Note** : To install `eos-prvsnr-cli` rpm from different build install, **replace 1791 with the required build number e.g 1800**
1. Identify the Primary node for setup  
1. Execute setup-provisioner script  **from primary node**    
    - **Ensure that the long hostname is set**
    * Setup provisioner on Primary node of EES cluster using command  
      $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner --srvnode-2=<fqdn of secondary node> <URL to latest build>`  
    e.g. to install build 1791 with srvnode-2's fqdn as *ssc-vm-c-XXX.colo.seagate.com* run:  
      $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner --srvnode-2=<Secondary Node FQDN> http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1791/`   
  **Use below command until the changes pushed.**    
  $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner --srvnode-2=<Secondary Node FQDN> --repo-src=gitlab VM-fixes`   
1.  Prepare the EOS deployment configuration file: **cluster.sls**
	`/opt/seagate/eos-prvsnr/pillar/components/cluster.sls`  
   Above file needs to be updated with cluster details, e.g. network interface names for mgmt and data channels details etc. 
      *  Identify the network interfaces to be used for mgmt and data channels.  
         For data channel, We should use eth1 and eth2.
         For mgmt channel, We should use eth0.
      *  Update this network details under network section for both the nodes in cluster.sls 
      *  Update storage devices with respect to `lsblk` result.   e.g. `/dev/vdb` and `/dev/vdc` instead of `/dev/sdb` and `/dev/sdc` 
         **NOTE**: Update only the fields shown with <-----  
         **NOTE**: Use documents from [required documents](#required-documents) section to determine parameters for your cluster.  
         **NOTE**: For LCO lab nodes all other IP addresses may be **kept** `null` - DHCP will be used to assign addresses.  
         $ `vi /opt/seagate/eos-prvsnr/pillar/components/cluster.sls`
         ```
         cluster:
		   cluster_ip:                         # Cluster IP for HAProxy
		   pvt_data_nw_addr: 192.168.0.0
		   mgmt_vip:                           # Management VIP for CSM
		   search_domains:                     # Do not update
		   dns_servers:                        # Do not update
		   type: ees                           # single/ees/ecs
		   node_list:
		   	 - srvnode-1
		   	 - srvnode-2
		   srvnode-1:
		   	 hostname: ssc-vm-c-xxx-colo.seagate.com  # setup-provisioner fills this
		   	 is_primary: true
		   	 bmc:
		   	 ip: <BMC_IP>		   <--- Autoupdates, so change only if requried
		   	 user: <BMC_User>	   <--- Update with BMC User if required
		   	 secret: <BMC_Secret>	   <--- Update with BMC Password if required
		   	 network:
		   	 mgmt_nw:                        # Management network interfaces
		   	   iface:
		   		 - eno1		   <--------- Provide interface identified for mgmt network(eth0). 
		   	   ipaddr:                       # DHCP is assumed if left blank
		   		 netmask: 255.255.0.0
		   	data_nw:                        # Data network interfaces
		   	  iface:
		   		- enp175s0f0       <--------- first data network interface name (eth1)
		   		- enp175s0f1       <--------- second data network interface name (eth2)
		      ipaddr:                       # DHCP is assumed if left blank
		   	  netmask: 255.255.0.0
		   	  pvt_ip_addr: 192.168.0.1      <--------- Remove this pvt_ip_addr value
		   	  roaming_ip: 192.168.0.3       <--------- Remove this roaming_ip value 
		   	gateway_ip:                     # Gateway IP of network. Not requried for DHCP.
		   	storage:
		   	  metadata_device:                # Device for /var/mero and possibly SWAP
		   	    - /dev/sdb                  <---------- Update wrt lsblk result e.g. /dev/vdb
		   	  data_devices:                   # Data device/LUN from storage enclosure
		   	    - /dev/sdc                  <---------- Update wrt lsblk result e.g. /dev/vdc
         ```
         **NOTE**: No roaming_ip is needed as HA is not being deployed   
         **NOTE**: Repeat/fill this information for srvnode-2's network section in cluster.sls  
         **NOTE**: Since deploying on VMs, No need to update `storage_enclosure.sls`  
         **NOTE**: Values above should be based on target primary/secondary node and leave any other values intact. Failing to provide these details correctly  may result in cluster deployment failure.  
   save and close the clustre.sls file  
  
1. Prepare the s3server file: **s3server.sls**
   `/opt/seagate/eos-prvsnr/pillar/components/s3server.sls`
	```
	s3server:
    version:
        eos-s3server: latest
        eos-s3iamcli: latest
    no_of_inst: 11                 <---------- Change this instant value 2 from 11
	```
1.  Prepare the release file: **release.sls**
	`/opt/seagate/eos-prvsnr/pillar/components/release.sls`
	```
	eos_release:
    target_build: VM-fixes         <---------- If require change this target_build to custom build 
				ex: http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1791/
    update:
        base_dir: /opt/seagate/eos/updates
        repos: {}  # dictionary with (release, source) pairs,
                   # source should be either an url (starts with 'http://' or 'https://')
                   # or one of special values: 'dir', 'iso'
	```
1.  Deploy the EOS cluster components and bootstrap the cluster. 
    * [ ] Ensure that hostnames in /opt/seagate/eos-prvsnr/pillar/components/cluster.sls are FQDNs
      ```
      [root@ssc-vm-c-453 components]# grep -i hostname /opt/seagate/eos-prvsnr/pillar/components/cluster.sls
        hostname: ssc-vm-c-453.colo.seagate.com
        hostname: ssc-vm-c-454.colo.seagate.com
      [root@ssc-vm-c-453 components]# 
      ```
    - Run deploy-eos  
    If you want to install full eos-stack(without HA) use below command     
    $ `sh /opt/seagate/eos-prvsnr/cli/src/deploy-eos-vm -v`   
    If you want to install IO states only use below command   
    $ `sh /opt/seagate/eos-prvsnr/cli/src/deploy-eos-vm --system-states --prereq-states --iopath-states`   
    `--iopath-states` will install `[eoscore, s3server and hare]`   
    `--ctrlpath-states` will install `[sspl, csm and uds]`  
    Apply only `--ctrlpath-states` is not supported, Since `--ctrlpath-states` are dependent with `--iopath-states`       
    **NOTE:** This will take some time to run, please be patient.	