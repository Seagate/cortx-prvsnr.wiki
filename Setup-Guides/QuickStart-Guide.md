[[_TOC_]]

# Required documents
* [EOS-LCO-VM-StaticIP-List](https://seagatetechnology-my.sharepoint.com/:x:/r/personal/pradeep_gothoskar_seagate_com/_layouts/15/Doc.aspx?sourcedoc=%7Bf3cd0857-848c-4bf6-97fd-1003309c02bd%7D&action=view&activeCell=%27Dev%27!C9&wdInitialSession=fe93460b-3fed-4f12-a27f-d1c5893d5f14&wdRldC=1) - source of Cluster Virtual IP addresses for LCO Lab nodes.
* [LCO Lab Systems](https://seagatetechnology.sharepoint.com/:x:/r/sites/EOS.Lab/Shared%20Documents/Longmont/LCO%20Lab%20Systems.xlsx?d=we681a5528a8140199d806c778619f267&csf=1&web=1&e=bgU7eD) - source of information about LCO Lab nodes: controller/ipmi credentials.

# Re-image server nodes
## Pune Lab
  If you want to reinstall the OS (RHEL 7.7) on the nodes in Pune lab, please follow [this guide](Re-Image-pune-system)  
## LCO Lab
  To reinstall OS on LCO lab use [this guide](Re-Image-LCO-system)  

# Prerequisites
Also check [these pre-prerequisites](../Setup-Guides/Prerequisites) before starting the list below  
  * [x] Check and ensure that the IPMI is configured and BMC IPs are assigned on both nodes.
  * [x] Ensure that **RHEL 7.7 OS is installed** and the kernel version is **3.10.0-1062.el7.x86_64**  
    Use: `lsb_release -a` command.
  * [x] Ensure that **direct network connection is done** between 2 servers nodes for private data network.   
  * [x] Ensure *(XXX How?)* that **SAS connections** from controllers to servers are **NOT cross connected**.
  * [x] Ensure that pools and volumes are created on controller and are mapped to both the servers.
    This can be done via controller web-interface *(XXX Link?)* on "Mappings" page.  
  * [x] Run eos-eos-prereqs script  **on both nodes**  

**Run Cortx prerequisite script:**  
  * [x] To install Cortx on RHEL with subscription manager enabled **(Recommended for RHEL systems)**:
    Check if subscription manager is enabled:  
    ```
    $ subscription-manager list | grep Status: | awk '{ print $2 }' && subscription-manager status | grep "Overall Status:" | awk '{ print $3 }'
    Subscribed  
    Current
    $  
    ```     
    **NOTE:** If above output is not seen, **please contact Infra team to setup the subscription manager on both nodes.**   
      If Subscription manager is enabled (as per output from above command) run following prerequisite script:  
      $ `curl http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/master/cli/src/cortx-prereqs.sh | bash -s`   

**OR**  

  * [x] If you don't want subscription manager on RHEL systems **(Not recommended)** you can optionally use following old way of running prerequisite script (which disables subscription manager):  
    $ `curl http://ci-storage.mero.colo.seagate.com/releases/eos/uploads/prvsnr_uploads/eos-install-prereqs.sh | bash -s`  

**NOTE:**  
  1. This will reboot the system only if it successfully installs the Mellanox Drivers, else no reboot is done.  
  1. This will setup the required RedHat repos- through subscription.  
  1. Seagate internal repos are set up manually in /etc/yum.repos.d/  

  * [x] Ensure mellanox drivers are installed on both nodes using prerequisite script mentioned above     

# Known issues
Before running the commands, please take a look at the known issues:
* [Known Issues for dual node setup](Known-issues-for-deploy-eos)

# Dual Node Setup on Hardware
1. Ensure that the [Prerequisites](Setup-Guides/QuickStart-Guide#prerequisites) are met and both systems are rebooted.  

1.  Ensure that all the volumes/LUNs mapped from storage enclosure to the servers are visible **on both servers**.  
    ```
    [root@sm10-r20 ~]# lsblk -S|grep SEAGATE
    sda  0:0:0:1    disk SEAGATE  5565             G265 sas
    sdb  0:0:0:2    disk SEAGATE  5565             G265 sas
    sdc  0:0:0:3    disk SEAGATE  5565             G265 sas
    sdd  0:0:0:4    disk SEAGATE  5565             G265 sas
    sde  0:0:0:5    disk SEAGATE  5565             G265 sas
    sdf  0:0:0:6    disk SEAGATE  5565             G265 sas
    sdg  0:0:0:7    disk SEAGATE  5565             G265 sas
    sdh  0:0:0:8    disk SEAGATE  5565             G265 sas
    sdi  0:0:1:1    disk SEAGATE  5565             G265 sas
    sdj  0:0:1:2    disk SEAGATE  5565             G265 sas
    sdk  0:0:1:3    disk SEAGATE  5565             G265 sas
    sdl  0:0:1:4    disk SEAGATE  5565             G265 sas
    sdm  0:0:1:5    disk SEAGATE  5565             G265 sas
    sdn  0:0:1:6    disk SEAGATE  5565             G265 sas
    sdo  0:0:1:7    disk SEAGATE  5565             G265 sas
    sdp  0:0:1:8    disk SEAGATE  5565             G265 sas
    [root@sm10-r20 ~]# 
    ```
    **NOTE: If the disk devices aren't listed as shown above please don't proceed, it will fail the deploy.**  
    **Try rebooting the servers and check again, if the disks aren't listed even after reboot, contact Provisioning or Infra team**. 

1. **Deploy Cortx**  
   - **Auto deploy** Cortx in single command **(Recommended)**:  
     Follow [this guide for auto deploy Cortx](EES-deployment-on-HW-using-auto-deploy-eos) using a single command  

     **OR**  

   - Deploy Cortx the old way **(manual)**:  
     Follow [This guide to Deploy Cortx manually](Setup-Guides/QuickStart-Guide/old-guide-2-node-setup-hw) using old steps 

# Dual Node Setup on Virtual Machine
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
# Teardown EOS  
  Follow [this guide](Setup-Guides/QuickStart-Guide/EOS-Teardown-Guide) to teardown EOS components.  
# S3client setup  
  Follow [this guide](Dev_Guide/Client-Setup) for s3client setup  
# Single Node Setup on HW
The single node setup is not support till further notice.
The guide can however be referred [here](Setup-Guides/Single-node-setup)
# Single Node Setup on Virtual Machine
**NOTE:** These steps for deploying eos stack on single node VM without HA
1. Ensure below Prerequisites are met.
	* Ensure that `hostname -f` returns **long hostname** (FQDN) e.g. ssc-vm-XXXX.colo.seagate.com & **NOT** ssc-vm-XXXX  
    Use `hostnamectl set-hostname <fqdn>` command to change it. Check is incorporated to `eos-install-prereqs.sh`
	* Ensure that VMs have four interfaces with ip assinged 
	Ex: lo, eth0, eth1 and eth2
	* Run eos-eos-prereqs script   
  \# `curl http://ci-storage.mero.colo.seagate.com/releases/eos/uploads/prvsnr_uploads/eos-install-prereqs.sh | bash -s no-reboot`   
1. Install Provisioner CLI rpm (**eos-prvsnr-cli**) from from the eos release repo :
    Packages are available here: http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908  
    select the build# directory from this link.  
    **Note**: packages can update in the middle of manual provisioning leading to different packages installed on cluster nodes. Consider numbered builds as possible option.

    **NOTE**: Following command will install eos-provisioner-cli RPM from the build# **1791**

    \# `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1791/$(curl -s http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1791/|grep eos-prvsnr-cli-1.0.0| sed 's/<\/*[^>]*>//g'|cut -d' ' -f1)`     
    **Note** : To install `eos-prvsnr-cli` rpm from different build install, **replace 1791 with the required build number e.g 1800**
  
1. Execute setup-provisioner script      
    - **Ensure that the long hostname is set**
    * Setup provisioner using command  
      $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -S --salt-master=<fqdn of node> <URL to latest build>`  
    e.g. to install build 1791 run:  
      $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -S --salt-master=ssc-vm-0177.colo.seagate.com http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1791/`   
  **Use below command until the changes pushed.**   
  $ `sh /opt/seagate/eos-prvsnr/cli/setup-provisioner -S --salt-master=ssc-vm-xxxx.colo.seagate.com --repo-src=gitlab VM-fixes`   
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
		   eosnode-1:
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
    * [ ] Ensure that hostname in /opt/seagate/eos-prvsnr/pillar/components/cluster.sls are FQDN
      ```
      [root@ssc-vm-0177 components]# grep -i hostname /opt/seagate/eos-prvsnr/pillar/components/cluster.sls
        hostname: ssc-vm-0177.colo.seagate.com
      [root@ssc-vm-0177 components]# 
      ```
    - Run deploy-eos  
    if you want install full eos-stack use below command   
    $ `sh /opt/seagate/eos-prvsnr/cli/src/deploy-eos-vm -S`   
    if you want install io-states only then use below command   
    $ `sh /opt/seagate/eos-prvsnr/cli/src/deploy-eos-vm -S –system-states --prereq-states --iopath-states`      
    `--iopath-states` will install `[eoscore, s3server and hare]`  
    `--ctrlpath-states` will install `[sspl, csm and uds]`  
    Apply only `--ctrlpath-states` is not supported, Since `--ctrlpath-states` are dependent with `--iopath-states`   
    **NOTE:** This will take some time to run, please be patient.

# References
  * CLI [Help](User-Guides/CLI)
