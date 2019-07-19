[[_TOC_]]

# Provision a New VM

## Provisioning with VirtualBox OVA
### Procure VM
Download the OVA image:-
http://ci-storage.mero.colo.seagate.com/prvsnr/vendor/centos/images/centos_7.5.1804_vbox.ova  

### Import OVA to VM
#### Follow the Picture step’s:-


  
![step_1](uploads/9ec1a06e2adda9997d48b8fe06eee1cf/step_1.png)   

#### You need to create two virtual disks for your VM.   
 
![step_2](uploads/b94a6aa637d6de21382b1700dc7225e2/step_2.png)  
![step_3](uploads/003453542ce7c296349ff04d062a0cdc/step_3.png)![step_4](uploads/8c041e97b54b84aa93685db7ccc232b5/step_4.png)  
![step_5](uploads/458b16ba6d1dd645834116f9a91d1439/step_5.png)


#### You can also watch the video of the VirtualBox OVA setup!  

https://drive.google.com/drive/folders/1FYhBOGnqKqBChcWQfxRoCNPgmGnN6scn 

### Provision VM
* Check configuration of VM  
$ `lsblk -a`  
$ `cat /etc/hosts`  

* Check and update the cluster configuration

Follow [these steps](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/SaltStack#prepare-the-config-files) to prepare the configuration

* Provision with Salt Highstate

    Follow [these steps](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/SaltStack#provision-using-salt-highstate) to provision the VM with salt highstate

## Provisioning with VMware OVA
### Procure VM
Download the OVA image:-
http://ci-storage.mero.colo.seagate.com/prvsnr/vendor/centos/images/centos_7.5.1804_vmware.ova  

### Provision VM
* Check configuration of VM  
$ `lsblk -a`  
$ `cat /etc/hosts`  

* Check and update the cluster configuration  

    Follow [these steps](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guide#generate-the-required-cluster-configuration-using-deploypy-script) to prepare the configuration

* Provision with Salt Highstate

    Follow [these steps ]http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guide#apply-component-states) to provision the VM with salt highstate


# Working with Existing VM [Modifying attached disks]  

**Note :- You cannot Increase the size of Present Disk's.**  
* Stop Mero cluster  
$ `hctl mero stop`  
* Cleanup Halon  
$ `systemctl start halon-cleanup`  

* Remove external virtual disk
* Attached new virtual disk  
 
![step_5](uploads/02e362e6c9e63a9586064e0b36577886/step_5.png)  
![step_5](uploads/67fb9e168acd1745c277ef494a3e2967/step_5.png)  
* Check disk size    
$ `lsblk -a` [ It will show the disk size ]  
 
* Modify   
$ `vim /opt/seagate/ees-prvsnr/pillar/components/cluster.sls`(If required, as new attached disk might be allotted a different device name)  

* Reconfigure Halon (This would update halon_facts.yaml based on changes made to cluster.sls)  
$ `salt-call state.apply components.halon`  
 
* Bootstrap cluster  

    Follow [these steps](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guide#provision-bootstrap-the-cluster) to bootstrap the cluster
