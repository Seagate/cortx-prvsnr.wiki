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
  * `sspl-test-1.0.2-7457b63.noarch`
 
http://ci-storage.mero.colo.seagate.com/releases/eos/eos1-sprint13/ **[ Make sure which Sprint Build you want to take ]**

* NOTE: You can check installed RPM'S with this commands `rpm -qa |grep` **Your rpm name**

* Run this command  
   
$ `cd /opt/seagate/sspl/test`  
$ `/opt/seagate/sspl/sspl_init`   
$ `./run_tests.sh`  

 
## Mero  

__Vagrant Sanity Test with MERO & HALON__  

* You need to install the MERO & HALON RPM'S.
  * Follow the commands:  
  
$ `cd /opt/seagate/ees-prvsnr`  
$ `cd /srv/components`   
$ `salt-call state.apply components.mero`  
$ `salt-call state.apply components.halon`  

* Mero / Halon 
 
`$ pdsh -w eos hctl mero status`

* NOTE: You need to make `.yaml` file before doing given below steps.  

[sanity_io.yaml.txt](uploads/b7588c33bd0a20759feb67f09f1c4d6b/sanity_io.yaml.txt) 
 
* Change this line with current ip address….
 
MERO_LOCAL_ADDR: `RGB(0,255,0) 127.0.0.1`@tcp:12345:41:302    
MERO_CONFD_ADDR: `RGB(0,255,0) 127.0.0.1`@tcp:12345:44:101  
MERO_HA_ADDR: `RGB(0,255,0) 127.0.0.1`@tcp:12345:34:101  
 
CLOVIS_PROF: <0x7000000000000001:0x57>  # Profile  
 Note :-   profile:    0x7000000000000001:0x57
 
CLOVIS_PROCESS_FID: `RGB(0,255,0) <0x7200000000000001:0x20>`  
   
Note :- `RGB(0,255,0) 0x7200000000000001:0x20`     127.0.0.1@tcp:12345:34:101 halon
 
`$ dd if=/dev/urandom of=/tmp/128M bs=1M count=128`  
`$ m0crate -S sanity_io.yaml -U`



## Halon

## S3Server  

__Vagrant Sanity Test with S3SERVER__  

* You need to install the S3SERVER RPM'S.
  * Follow the commands: 
 
$ `cd /opt/seagate/ees-prvsnr`  
$ `cd /srv/components`  
$ `salt-call state.apply components.s3server`

* Create Account

`$ s3iamcli CreateAccount -n cloud -e cloud@seagate.com`

* Create an account  
 
`$ Enter Ldap User Id :   sgiamadmin`  
`$ Enter Ldap password :    ldapadmin`   

* Replace the old AccessKeyId & SecretKey with generated new AccessKeyId & SecretKey.  

`$ vim ~/.s3cfg`  
 	
* List all accounts information.

`$ s3iamcli ListAccounts`  

* Bucket creation.
 
`$ s3cmd -c /root/.s3cfg mb s3://seagate`  

* List existing buckets information
 
`$ s3cmd -c /root/.s3cfg ls`  

* Upload an object  

`$ cat > hello.txt`  
Hello World!  

`$ s3cmd -c /root/.s3cfg put hello.txt s3://seagate`  
upload: 'hello.txt' -> 's3://seagate/hello.txt'  [1 of 1]
13 of 13   100% in    0s   116.78 B/s  done
   	
* Download an object
		
`$ s3cmd -c /root/.s3cfg get s3://seagate/hello.txt`  
download: 's3://seagate/hello.txt' -> './hello.txt'  [1 of 1]
13 of 13   100% in    0s   171.11 B/s  done
		
`$ cat hello.txt` 
Hello World!
	
 
* List Objects in the Buckets
`$ s3cmd -c /root/.s3cfg ls s3://seagate/`  
 
* Delete file from bucket 
`$ s3cmd -c /root/.s3cfg del s3://seagate/hello.txt`  
	
* Remove bucket
`$ s3cmd -c /root/.s3cfg rb s3://seagate`  
  
