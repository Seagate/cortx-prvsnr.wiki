# Auto Deploy - Provisioner CLI Commands for HW

`auto_deploy` CLI command will setup Salt, Provisioner and deploy all components on both nodes.

Salt configuration will have multi-master support to recover/replace a node, if failed. 

# Before You Start: Pre-requisites  

Checklist:
  - [ ]  **Do you have both ISOs (OS and CORTX) _and_ corresponding `cortx-prep-<version>.sh` script?**
  - [ ]  Do you have the right Management VIP for the setup?  
  - [ ]  Do you have the right Cluster IP for the setup?  
  - [ ]  Do you have the IP address for public data network for each server (replace `enp175s0f0` with proper interface name): `ip a | grep inet | grep enp175s0f0 | egrep -v 'secondary|inet6'`? 
  - [ ]  Do you see the LUNs on the execution of this command: `lsblk -S`?  
  - [ ]  Do both the systems on your setup have valid hostnames, are the hostnames accessible: ping <hostname>?  
  - [ ]  Do you have a valid Username/Password for BMC on both server nodes? Have you tested them?  
  - [ ]  Have you setup In-band? 
  - [ ]  Do you have IPs for both storage controllers? (for inband these should be `10.0.0.2` & `10.0.0.3`)?  
  - [ ]  Do you have the username and password for the controllers?  
  - [ ]  Have you checked if the controllers are accessible with the data that you have collected?  
  - [ ]  Did you check connectivity to Controller-A? `ssh <controller_username>@<controller_a_ip>` (use controller password)  
  - [ ]  Did you check connectivity to Controller-B? `ssh <controller_username>@<controller_b_ip>` (use controller password)   
  - [ ]  Have you disabled cross-connect using `lsiutil`?
  - [ ]  Are you reinstalling the existing setup? If so, have you applied a workaround to clean up the existing LVM metadata on the enclosure volumes ([method 1](https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack#manual-fix-in-case-the-node-has-been-reimaged), [method 2](https://github.com/Seagate/cortx-prvsnr/wiki/Alternative-method-for-removing-LVM-metadata-information-from-enclosure-volumes))?

# Using `provisioner auto_deploy` CLI 

## Method-1: Using local ISOs

This is the **primary deployment method** for CORTX software.

1.  Install the OS on both servers
    1. If using the Satellite-based method, proceed to the next step
    1. If using the USB-based method, update the hostnames (FQDN) on both servers. Run:

    ```
    hostnamectl set-hostname --static --transient --pretty <FQDN>
    ```

1.  Verify In-Band configuration (it should be done automatically, regardless of method of OS installation)

1.  Using `lsiutil`, disable cross-connect

1.  If reinstalling the existing system, apply the workaround for LVM metadata

1.  Download both ISOs **and** corresponding `cortx-prep-<version>.sh` script to **both** servers to `/opt/isos`. Run:

    ```
    cd /opt/isos
    curl -O https://<RE_server>/software_release/cortx-os-<version>.iso
    curl -O https://<RE_server>/software_release/cortx-<version>-single.iso
    curl -O https://<RE_server>/software_release/cortx-prep-<version>.sh
    ```
    Replace `<version>` with the correct version. 

1.  Log in to [future] primary server (Server-A) and change permissions of `/opt/isos/cortx-prep-<version>.sh`. Run:

    ```
    chmod +x /opt/isos/cortx-prep-<version>.sh
    ```

1.  From Server-A, execute `cortx-prep-<version>.sh` to install Provisioner and required libraries and python modules. Run:

    ```
    /opt/isos/cortx-prep-<version>.sh
    ```

1.  Create `config.ini` file. Refer to [this section](https://github.com/Seagate/cortx-prvsnr/wiki/Auto-Deploy-Provisioner-CLI-Commands/_edit#configini-example) for an example.

1.  Download `config.ini` to the primary server (Server-A), for example, to `/root`

1.  Install CORTX software using local ISOs. Run:

    ```
    provisioner auto_deploy --console-formatter full --logfile --logfile-filename /var/log/seagate/provisioner/setup.log \
      --source iso --config-path /root/config.ini --ha \
      --iso-cortx /opt/isos/cortx-<version>-single.iso 
      --iso-os /opt/isos/cortx-os-<version>.iso \
      srvnode-1:st1-node-a.colo.seagate.com \
      srvnode-2:st1-node-b.colo.seagate.com
    ```
    Replace `<version>` with the correct version.

    **NOTE:** This command will ask for nodes password during the initial cluster setup.

1.  Verify the installation. Refer to [this section](https://github.com/Seagate/cortx-prvsnr/wiki/Auto-Deploy-Provisioner-CLI-Commands/_edit#cluster-installation-verification) for the list of commands.  

1.  Using `lsiutil`, re-enable cross-connect


## Method-2: Using remotely-hosted ISOs

**NOTE:** This method is **NOT** a preferred method of installing CORTX software. However, the method is supported.

1.  Install the OS on both servers
    1. If using the Satellite-based method, proceed to the next step
    1. If using the USB-based method, update the hostnames (FQDN) on both servers. Run:

    ```
    hostnamectl set-hostname --static --transient --pretty <FQDN>
    ```

1.  Verify In-Band configuration (it should be done automatically, regardless of method of OS installation)

1.  Using `lsiutil`, disable cross-connect

1.  If reinstalling the existing system, apply the workaround for LVM metadata

1.  Identify the primary node (Server-A) and install Provisioner and required libraries and python modules on it. Run:

    1.  Install git using yum  
        ```  
        yum install git -y    
        ```  
        **NOTE:** If you used USB-based install method for OS, you may need to download the OS ISO and mount it.

    1.  Install Provisioner API
        ```
        yum install -y python3
        python3 -m venv venv_cortx
        source venv_cortx/bin/activate
        ```  

        For latest **main** branch:  
        ```
        pip3 install -U git+https://github.com/Seagate/cortx-prvsnr@main#subdirectory=api/python 
        ```  

        For latest **cortx-1.0** branch:  
        ```
        pip3 install -U git+https://github.com/Seagate/cortx-prvsnr@cortx-1.0#subdirectory=api/python 
        ``` 

1.  Create `config.ini` file. Refer to [this section](https://github.com/Seagate/cortx-prvsnr/wiki/Auto-Deploy-Provisioner-CLI-Commands/_edit#configini-example) for an example.

1.  Download `config.ini` to the primary server (Server-A), for example, to `/root`

1.  Install CORTX software using remotely-hosted ISOs. Run:
    ```
    provisioner auto_deploy --console-formatter full --logfile \
       --logfile-filename /var/log/seagate/provisioner/setup.log --source rpm \
       --config-path ~/config.ini --ha \
       --dist-type bundle \  
       --target-build '<path to base url for hosted repo>' \  
       srvnode-1:<fqdn:primary_hostname> \
       srvnode-2:<fqdn:secondary_hostname>
    ```
    **NOTE:** `--target-build` should be link to base url for hosted repo OR Single ISO

1.  Verify the installation. Refer to [this section](https://github.com/Seagate/cortx-prvsnr/wiki/Auto-Deploy-Provisioner-CLI-Commands/_edit#cluster-installation-verification) for the list of commands. 

1.  Using `lsiutil`, re-enable cross-connect


## Method-3: Deployment based on component groups

**NOTE:** This method is an **advanced** approach that could be used for development purposes only.

1.  Install the OS on both servers
    1. If using the Satellite-based method, proceed to the next step
    1. If using the USB-based method, update the hostnames (FQDN) on both servers. Run:

    ```
    hostnamectl set-hostname --static --transient --pretty <FQDN>
    ```

1.  Verify In-Band configuration (it should be done automatically, regardless of method of OS installation)

1.  Using `lsiutil`, disable cross-connect

1.  If reinstalling the existing system, apply the workaround for LVM metadata

1.  Identify the primary node (Server-A) and install Provisioner and required libraries and python modules on it. Run:

    1.  Install git using yum  
        ```  
        yum install git -y    
        ```  
        **NOTE:** If you used USB-based install method for OS, you may need to download the OS ISO and mount it.

    1.  Install Provisioner API
        ```
        yum install -y python3
        python3 -m venv venv_cortx
        source venv_cortx/bin/activate
        ```  

        For latest **main** branch:  
        ```
        pip3 install -U git+https://github.com/Seagate/cortx-prvsnr@main#subdirectory=api/python 
        ```  

        For latest **cortx-1.0** branch:  
        ```
        pip3 install -U git+https://github.com/Seagate/cortx-prvsnr@cortx-1.0#subdirectory=api/python 
        ``` 

1. Deploy using component groups:

   1. system component group
      ```
      provisioner deploy_dual --states system
      ```

   2. prereq component group
      ```
      provisioner deploy_dual --states prereq
      ```

   3. sync component group
      ```
      provisioner deploy_dual --states sync
      ```

   4. iopath component group
      ```
      provisioner deploy_dual --states iopath
      ```

   5. ha component group
      ```
      provisioner deploy_dual --states ha
      ```

   6. controlpath component group
      ```
      provisioner deploy_dual --states controlpath
      ```

   7. backup component group
      ```
      provisioner deploy_dual --states backup
      ```

1.  Verify the installation. Refer to [this section](https://github.com/Seagate/cortx-prvsnr/wiki/Auto-Deploy-Provisioner-CLI-Commands/_edit#cluster-installation-verification) for the list of commands. 

1.  Using `lsiutil`, re-enable cross-connect


## `config.ini` example
     
**IMPORTANT NOTE: Please check every detail in this file correctly according to your node.**  
**Verify interface names are correct as per your node**  

        ```
        [cluster]
        cluster_ip=172.19.222.12
        mgmt_vip=10.237.65.63

        [storage_enclosure]
        type=5U84
        controller.primary_mc.ip=10.237.66.68
        controller.secondary_mc.ip=10.237.65.123
        controller.user=manage
        controller.secret='!manage'
        controller.type=

        [srvnode-1]
        hostname=iu12-r22.pun.seagate.com
        network.mgmt_nw.iface=eno1,eno2
        network.data_nw.public_ip_addr=172.19.22.12
        network.data_nw.iface=enp24s0f0, enp24s0f1
        bmc.user=ADMIN
        bmc.secret='ADMIN1'

        [srvnode-2]
        hostname=iu10-r22.pun.seagate.com
        network.mgmt_nw.iface=eno1
        network.data_nw.public_ip_addr=172.19.22.10
        network.data_nw.iface=enp24s0f0, enp24s0f1
        bmc.secret='ADMIN1'
        bmc.user=ADMIN
        ```

        **Optional input** : `public_ip_addr`. Remaining data from `config.ini` is mandatory.


## Cluster installation verification

1.  Once auto_deploy command is executed successfully, verify salt master setup on both nodes (setup verification checklist):

     ```
    salt '*' test.ping  
    salt "*" service.stop puppet
    salt "*" service.disable puppet
    salt '*' pillar.get release  
    salt '*' grains.get node_id  
    salt '*' grains.get cluster_id  
    salt '*' grains.get roles  
    ``` 
        
1.  Verify cortx cluster status:  
    ```
    pcs status
    ```

1.  Get build details:
    ```
    provisioner get_release_version
    ```

# Known issues:  

**Please refer to [the list of known issues](https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack) for the full up to date information.**

**Specific highlights / most common issues:**

1. Known Issue 19: [Known Issue 19: LVM issue - auto-deploy fails during provisioning of storage component (EOS-12289)](https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack#manual-fix-in-case-the-node-has-been-reimaged)


1. Pillar data changes after node reboot

   Reason: GlusterFS service doesn't automatically start after node reboot.

   Solution: Restart Gluster services and re-mount shared volumes:

   ```
   salt "*" service.start glusterd.service
   salt "*" service.start glusterfsd.service
   salt "*" service.start glusterfssharedstorage.service
   salt "*" cmd.run "mount -a"
   salt "*" saltutil.refresh_pillar
   ```

# Node Replacement  

**replace_node** CLI command helps to recover/replace node from a failed state 

## Prerequisites: 
1.  At least one node must be in a healthy state (salt master should be running)

## Steps: Run Replace Node
Refer Wiki: [Node-Replacement](Node-Replacement)