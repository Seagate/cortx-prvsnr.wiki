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

## Halon

## S3Server