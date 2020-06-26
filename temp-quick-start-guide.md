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




