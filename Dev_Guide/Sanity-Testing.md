[[_TOC_]]

# Sanity Testing

### SSPL Sanity Testing
http://ci-storage.mero.colo.seagate.com/releases/eos/    
**[ Make sure which Sprint Build you want to take ]**  

* Changing defaults.yaml file video.   
  * https://drive.google.com/drive/folders/1bOav7abzlzMPVOFD6-UeFCxSxGc76pOC

>  This also installs and runs sspl sanity test suite

> * NOTE: You can check installed RPM'S with this commands `rpm -qa |grep` **Your rpm name**
>
> * Runs these commands (Execution of sspl sanity test suite)  
> $ `yum install -y sspl-test`  
> $ `cd /opt/seagate/sspl/test`  
> $ `/opt/seagate/sspl/sspl_init`  
> $ cp /opt/seagate/sspl/low-level/files/opt/seagate/sspl/conf/sspl.conf.EES /etc/sspl.conf  
> Change the port number to 8090 from 80 in `/etc/sspl.conf` in [STORAGE_ENCLOSURE] section.  
`sed -i 's/controller_port=80/controller_port=8090/g' /etc/sspl.conf`      
> $ `sudo rm -rf /var/sspl/orig-data/`        
> $ `./run_tests.sh`  
  
### Note :-  It will ask for installing lettuce.  

> $ curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py  
> $ pip install -U pip  
> $ pip install lettuce   
> $ pip install Flask  

>  Note: If you want to Reset `sspl` component use the command given below:  
	$ salt-call state.apply components.sspl.teardown

### Mero & Halon Sanity testing
$ `hctl mero status`

* NOTE: You need to make `yaml` file before doing given below steps.  
`sanity_io.yaml`
```
CrateConfig_Sections: [MERO_CONFIG, WORKLOAD_SPEC]

MERO_CONFIG:
   MERO_LOCAL_ADDR: 172.28.128.6@tcp:12345:41:302
   MERO_CONFD_ADDR: 172.28.128.3@tcp:12345:44:101
   MERO_HA_ADDR: 172.28.128.6@tcp:12345:34:101
   CLOVIS_PROF: <0x7000000000000001:0x6d>  # Profile
   LAYOUT_ID: 1                     # Defines the UNIT_SIZE
   IS_OOSTORE: 1                    # Is oostore-mode?
   IS_READ_VERIFY: 0                # Enable read-verify?
   CLOVIS_TM_RECV_QUEUE_MIN_LEN: 16 # Minimum length of the receive queue
   CLOVIS_MAX_RPC_MSG_SIZE: 65536   # Maximum rpc message size
   CLOVIS_PROCESS_FID: <0x7200000000000001:0xd>
   CLOVIS_IDX_SERVICE_ID: 1

LOG_LEVEL: 4  # err(0), warn(1), info(2), trace(3), debug(4)

WORKLOAD_SPEC:               # Workload specification section
   WORKLOAD:                 # First Workload
      WORKLOAD_TYPE: 1       # Index(0), IO(1)
      WORKLOAD_SEED: tstamp  # SEED to the random number generator
      OPCODE: 3              # CREATE(0), DELETE(1), READ(2), WRITE(3)
      CLOIVS_IOSIZE: 4k      # Total Size of IO to perform per object
      BLOCK_SIZE: 4k         # In N+K conf set to (N * UNIT_SIZE) for max perf
      BLOCKS_PER_OP: 1       # Number of blocks per Clovis operation
      MAX_NR_OPS: 1          # Max concurrent operations per thread
      NR_OBJS: 1024           # Number of objects to create by each thread
      NR_THREADS: 1          # Number of threads to run in this workload
      RAND_IO: 1             # Random (1) or sequential (0) IO?
      MODE: 1                # Synchronous=0, Asynchronous=1
      THREAD_OPS: 0          # All threads write to the same object?
      NR_ROUNDS: 1           # Number of times this workload is run
      EXEC_TIME: unlimited   # Execution time (secs or "unlimited")
      SOURCE_FILE: /tmp/128M # Source data file
```

* In the above file, change these lines with local IP address:
> MERO_LOCAL_ADDR: `127.0.0.1`@tcp:12345:41:302    
> MERO_CONFD_ADDR: `127.0.0.1`@tcp:12345:44:101  
> MERO_HA_ADDR: `127.0.0.1`@tcp:12345:34:101  

> CLOVIS_PROF: <0x7000000000000001:0x57>  # Profile  
Note :-   profile:    0x7000000000000001:0x57
 
> CLOVIS_PROCESS_FID: `<0x7200000000000001:0x20>`  
Note :- `0x7200000000000001:0x20`  127.0.0.1@tcp:12345:34:101 halon

`$ dd if=/dev/urandom of=/tmp/128M bs=1M count=128`  
`$ m0crate -S sanity_io.yaml -U`  
> Note: If you want to Reset `mero` component use the command given below:  
	$ salt-call state.apply components.mero.teardown  

### S3 Sanity Testing
* Create S3 IAM Account  
 $ `s3iamcli CreateAccount -n cloud -e cloud@seagate.com`

*  Account Password     
$ `Enter Ldap User Id :   sgiamadmin`  
$ `Enter Ldap password :    ldapadmin`   

* Create User  
 $ `s3iamcli CreateUser -n cloud -e cloud@seagate.com`    

* Replace the old AccessKeyId & SecretKey with generated new AccessKeyId & SecretKey  
$ `vim ~/.s3cfg`  
	
* List all accounts information  
$ `s3iamcli ListAccounts`  

* Bucket creation  
$ `s3cmd -c /root/.s3cfg mb s3://seagate`  

* List existing buckets information  
$ `s3cmd -c /root/.s3cfg ls`  

* Upload an object  
$ `cat > hello.txt`  
_Hello World!_  

  $ `s3cmd -c /root/.s3cfg put hello.txt s3://seagate`  
_upload: 'hello.txt' -> 's3://seagate/hello.txt'  [1 of 1]
13 of 13   100% in    0s   116.78 B/s  done_  
 	
* Download an object  
$ `s3cmd -c /root/.s3cfg get s3://seagate/hello.txt`  
_download: 's3://seagate/hello.txt' -> './hello.txt'  [1 of 1]
13 of 13   100% in    0s   171.11 B/s  done_  
 
  $ `cat hello.txt`  
    _Hello World!_
	
* List Objects in the Buckets  
$ `s3cmd -c /root/.s3cfg ls s3://seagate/`  
 
* Delete file from bucket   
$ `s3cmd -c /root/.s3cfg del s3://seagate/hello.txt`  
	
* Remove bucket  
$ `s3cmd -c /root/.s3cfg rb s3://seagate`  

* Create account login profile  
  $ `s3iamcli createaccountloginprofile -n cloud --password abcdef --access_key 8BizyuGKRviN-1treUgmIg --secret_key SokgBq6sIQv9mF7Yxr7vIYVy8sbcs3PTESShvCAg`  

* Get account login profile  
  $ `s3iamcli getaccountloginprofile -n cloud --password abcdef --access_key 8BizyuGKRviN-1treUgmIg --secret_key SokgBq6sIQv9mF7Yxr7vIYVy8sbcs3PTESShvCAg` 

* Create user login profile   
  $ `s3iamcli createuserloginprofile -n cloud --password abcdef --access_key 8BizyuGKRviN-1treUgmIg --secret_key SokgBq6sIQv9mF7Yxr7vIYVy8sbcs3PTESShvCAg`  

* Get user login profile  
  $ `s3iamcli getuserloginprofile -n cloud --password abcdef --access_key 8BizyuGKRviN-1treUgmIg --secret_key SokgBq6sIQv9mF7Yxr7vIYVy8sbcs3PTESShvCAg`   
  
> Note: If you want to Reset `s3server` component use the command given below:  
	$ salt-call state.apply components.s3server.teardown