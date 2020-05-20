# Deploy EES on Hardware using auto-deploy-eos script and subscription manager on RedHat system:  

## Prerequisites  
1. Ensure RedHat subscription manager is enabled on both the systems.  
   ```
   $ subscription-manager list | grep Status: | awk '{ print $2 }' && subscription-manager status | grep "Overall Status:" | awk '{ print $3 }'
   Subscribed  
   Current  
   ``` 
1. Ensure all [prerequisite steps](Setup-Guides/QuickStart-Guide#prerequisites) are followed except the prerequisite script, instead run following prerequisite-script:  
   $`curl http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/master/cli/src/cortx-prereqs.sh | bash -s`  
   **NOTE:**
     1. This will reboot the system only if it successfully installs the Mellanox Drivers, else no reboot is done.  
     1. This will setup the required repos- through subscription.  
     1. Ensure mellanox drivers are installed on both nodes using prerequisite script mentioned above     


## Auto deploy on both nodes  

1. In order to run end to end auto deployment script successfully the systems need to be in clean state**   
   * Ensure both the nodes are either:  
     - freshly imaged  
          OR  
     - Cleanly teared down using ./destroy-eos scirpt with --remove-prvsnr option.  
       - Check teardown steps [here](Setup-Guides/QuickStart-Guide/EOS-Teardown-Guide#wipe-out-everything-including-provisioner-packages)


1. Download the auto-deploy-script on primary node:  
   For deploying master build:  
   $ `curl http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/master/cli/src/auto-deploy-eos -o auto-deploy-eos; chmod a+x auto-deploy-eos`  

   For deploying Cortx-Beta-RC2 build:  
   $ `curl http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/3e504b8c96f20cb1e3d95b20e81f144a80270446/cli/src/auto-deploy-eos -o auto-deploy-eos; chmod a+x auto-deploy-eos`  

1. Gather following details before proceeding further:  
   1. Secondary node hostname.  
   1. Secondary node password  
   1. Cluster IP  (Public data IP)  
   1. Management VIP (for csm)  
   1. Network interface name for public data network  
   1. Network interface name for private data network (direct connect)  
   1. IP address for n/w interface provided for point 5
   1. IP address for interface provided for point 5
   1. Controller A IP address  
   1. Controller B IP address  
   1. User name of controller  
   1. Password for controller user  

1. Run auto-deploy-eos script:  
   ```
   Usage:  
   auto-deploy-eos { -s <node-2 hostname> -p <node-2 password>  
                     -C <cluster-ip> -V <management VIP>  
                     -t <target build url for EOS>  
                     [Optional Arguments] }  
   Optional Arguments:  
      -n  <NETWORK IF>     Public n/w interface name (default enp175s0f0)  
      -N  <NETWORK IF>     Private n/w interface name (default enp175s0f1).  
                           Network interface for direct connect.  
      -i  <IP ADDRESS>      IP address for public n/w interface name on node-1.  
                           This IP will be assigned to the n/w interface  
                           provided for -n option.  
                           Omit this option if ip is already set by DHCP  
      -I  <IP ADDRESS>      IP address for public n/w interface name on node-2,  
                           This IP will be assigned to the n/w interface name  
                           provided for -N option.  
                           Omit this option if ip is already set by DHCP.  
      -A  <IP ADDRESS>     IP address of controller A (default 10.0.0.2)
      -B  <IP ADDRESS>     IP address of controller B (default 10.0.0.3)  
      -U  <USER NAME>      User for controller (default 'manage')  
      -P  <PASSWORD>       Password for controller (default 'passwd')  
   ```
   So, -s, -p, -C, -V & -t options are mandetaory. Rest of the options can be skipped depending upon the hardware and default values in cluster.sls and storage_enclosure.sls pillars.  

1. Run auto-deploy-eos.  
   e.g. for seconday node as sm28-r22.pun.seagate.com, password seagate, cluster ip 172.19.222.27, mgmt vip 10.230.215.45, public network interface name as enp216s0f0, private network interface name enp216sof1, ip address of public network interface (enp216s0f0) is 172.19.22.27, ip address of public network interface (enp216s0f1) as 172.19.22.28, IP addresses of controller A & B as 10.230.10.2, 10.230.10.3 respectively, controller user name as 'manage' and password as '!manage' run following command to install EOS build no 1846.  

  $ `auto-deploy-eos -s sm27-r22.pun.seagate.com -p 'seagate' -C 172.19.222.27 -V 10.230.215.45 -n enp216s0f0 -N enp216s0f1 -i 172.19.22.27 -I 172.19.22.28 -A 10.230.10.2 -B 10.230.10.3 -U manage -P 'Seagate123$' -t http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1846/`    

  This will do following  
  - Install eos-prvsnrr-cli rpms on both nodes  
  - run setup-provisioner  
  - configure pillar values provided as input to the script  
  - run deploy-eos.  

  Since the script might take some time to finish the logs can be checked at `/var/log/seagate/provisioner/auto-deploy-eos.log` to monitor the progress separately.  

