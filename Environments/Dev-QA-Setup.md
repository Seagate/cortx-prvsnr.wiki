[[_TOC_]]

# Provisioning with VirtualBox OVA
## Procure VM
Download the OVA image:-
http://ci-storage.mero.colo.seagate.com/prvsnr/vendor/centos/images/centos_7.5.1804_vbox.ova  

## Import OVA to VM
### Follow the Picture step’s:-


  
![step_1](uploads/9ec1a06e2adda9997d48b8fe06eee1cf/step_1.png)   

### You need to create two virtual disks for your VM.   
 
![step_2](uploads/b94a6aa637d6de21382b1700dc7225e2/step_2.png)  
![step_3](uploads/003453542ce7c296349ff04d062a0cdc/step_3.png)![step_4](uploads/8c041e97b54b84aa93685db7ccc232b5/step_4.png)  
![step_5](uploads/458b16ba6d1dd645834116f9a91d1439/step_5.png)


### You can also watch the video of the VirtualBox OVA setup!  

https://drive.google.com/drive/folders/1FYhBOGnqKqBChcWQfxRoCNPgmGnN6scn 

## Provision VM
* Check configuration of VM  
$ `lsblk -a`  
$ `cat /etc/hosts`  

* Check and update the cluster configuration  
$ `cat/opt/seagate/ees-prvsnr/pillar/components/system.sls`  

* Provision with Salt  
$ `salt-call state.apply`  
$ `hctl mero bootstrap`  
$ `hctl mero status`

# Provisioning with VMware OVA
## Procure VM
Download the OVA image:-
http://ci-storage.mero.colo.seagate.com/prvsnr/vendor/centos/images/centos_7.5.1804_vmware.ova  

## Provision VM
* Check configuration of VM  
$ `lsblk -a`  
$ `cat /etc/hosts`  

* Check and update the cluster configuration  
$ `cat/opt/seagate/ees-prvsnr/pillar/components/system.sls`  

* Provision with Salt  
$ `salt-call state.apply`  
$ `hctl mero bootstrap`  
$ `hctl mero status`


# Working with Existing VM’S  

Remove external virtual disk

Attached new virtual disk

Check disk “ $ lsblk -a “

Modify system.sls [ Note :- If it needs to be required ]

Stop Mero cluster “ $ hctl mero stop “

Cleanup “ $ systemctl start halon-cleanup “

$ salt-call state.apply component.halon

$ hctl mero bootstrap

$ hctl mero status


# Working with New VM’S

Fatch OVA Image..

http://ci-storage.mero.colo.seagate.com/prvsnr/vendor/centos/images/ 

Attached external virtual disk

Check disk “ $ lsblk -a “ [ Note :- If it needs to be required ]

$ salt-call state.apply

$ hctl mero bootstrap

$ hctl mero status

