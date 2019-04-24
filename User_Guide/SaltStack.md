[[_TOC_]]

# Introduction
https://docs.saltstack.com/en/latest/topics/index.html

# Provisioning EOS Components
## Platform

## SSPL
__Vagrant Sanity Test with SSPL__
* You need to install the SSPL RPM'S.
  * Follow the commands:  
$ `cd /opt/seagate/ees-prvsnr`  
$ `cd /srv/components`   
$ `salt-call state.apply components.sspl`  
* NOTE: You need to install one more RPM'S of SSPL.  
http://ci-storage.mero.colo.seagate.com/releases/eos/eos1-sprint13/  
* Run this command   
$ `cd /opt/seagate/sspl/test`  
$ `/opt/seagate/sspl/sspl_init`   
$ `./run_tests.sh`  

 
## Mero  

__Vagrant Sanity Test with SSPL__
* You need to install the SSPL RPM'S.
  * Follow the commands:  
$ `cd /opt/seagate/ees-prvsnr`  
$ `cd /srv/components`   

* Mero / Halon 
 
`$ Check ip a`
`$ ssh-copy-id root@192.168.215.150`
* Note :- Change the ip address to your current machine ip.
 
`$ pdsh -w eos hctl mero status`
 
* Change this line with current ip address….
 
MERO_LOCAL_ADDR: 127.0.0.1@tcp:12345:41:302
   MERO_CONFD_ADDR: 127.0.0.1@tcp:12345:44:101
   MERO_HA_ADDR: 127.0.0.1@tcp:12345:34:101
 
CLOVIS_PROF: <0x7000000000000001:0x57>  # Profile
 Note :-   profile:    0x7000000000000001:0x57
 
CLOVIS_PROCESS_FID: <0x7200000000000001:0x20>
Note :- 0x7200000000000001:0x20     127.0.0.1@tcp:12345:34:101 halon
 
`$ dd if=/dev/urandom of=/tmp/128M bs=1M count=128`
`$ m0crate -S sanity_io.yaml -U`



## Halon

## S3Server