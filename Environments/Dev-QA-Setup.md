[[_TOC_]]

# Provisioning with VirtualBox OVA
## Procure VM
Download the OVA image:-
http://ci-storage.mero.colo.seagate.com/prvsnr/vendor/centos/images/centos_7.5.1804_vbox.ova  

## Import OVA to VM
Follow the Picture step’s:-
{{image.png}}

You need to create two virtual disks for your VM.
{{image.png}}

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
