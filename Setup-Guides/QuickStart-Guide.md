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
      If Subscription manager is enabled (as per output from above command) run following prerequisite script **(for master)**:  
      $ `curl http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/master/cli/src/cortx-prereqs.sh | bash -s`   

      For deploying the Beta builds use prerequisite script from **Beta branch**:  
      $ `curl http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/Cortx-v1.0.0_Beta/cli/src/cortx-prereqs.sh | bash -s`  

**OR**  

  * [x] If you don't want subscription manager enabled, run **(for master)**:  
    $ `curl http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/master/cli/src/cortx-prereqs.sh -o cortx-prereqs.sh; chmod a+x cortx-prereqs.sh; ./cortx-prereqs.sh --disable-sub-mgr`  

    For deploying the Beta builds use prerequisite script from **Beta branch**:  
    $ `curl http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/raw/Cortx-v1.0.0_Beta/cli/src/cortx-prereqs.sh -o cortx-prereqs.sh; chmod a+x cortx-prereqs.sh; ./cortx-prereqs.sh --disable-sub-mgr`  

**NOTE:**  
  1. This will reboot the system only if the Mellanox Drivers are installed, if Mellanox Drivers are already installed no reboot is done.  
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

# Teardown EOS  
  Follow [this guide](Setup-Guides/QuickStart-Guide/EOS-Teardown-Guide) to teardown EOS components.  

# Cortx Setup on Virtual Machines
  Follow [this guide to setup Cortx on dual node VM](Setup-Guides/Cortx-setup-on-VM)
  Follow [this guide to setup Cortx on single node VM](Setup-Guides/Cortx-setup-on-VM-singlenode)
# S3client setup  
  Follow [this guide](Dev_Guide/Client-Setup) for s3client setup  

# Single Node Setup on HW
The single node setup is not support till further notice.
The guide can however be referred [here](Setup-Guides/Single-node-setup)



# References
  * CLI [Help](User-Guides/CLI)
