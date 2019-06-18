[[_TOC_]]

# Introduction
https://docs.saltstack.com/en/latest/topics/index.html

# Setting up the VM


## Non-vagrant Setup
* It is essential to clone this repo before proceeding any further  
  $ `sudo su`
  $ `mkdir /opt/seagate`  
  $ `cd /opt/seagate`  
  $ `git clone http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr.git`

* Setup SaltStack yum repo  
  $ `cp /opt/seagate/ees-prvsnr/files/etc/yum.repos.d/saltsatck.repo /etc/yum.repos.d/saltstack.repo`

* Install `salt-minion`  
  $ `yum install salt-minion`

* Setup Salt minion to execute in masterless mode:  
  $ `cp /etc/salt/minion /etc/salt/minion.org`  
  $ `cp /opt/seagate/ees-prvsnr/files/etc/salt/minion /etc/salt/minion`

 * Stop and disable minion service  
  $ `systemctl stop salt-minion`  
  $ `systemctl disable salt-minion`


## Vagrant setup
Everything is taken care during `vagrant up` by Vagrantfile provisioning section.
For more information refer: [Vagrant Setup](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User_Guide/Vagrant_Setup)  
Change user to *root*  
$ `sudo su`


# Prepare the config files
### Prepare Base cluster config
Populate the system config file with relevant values for both candidate nodes in EES server pair:  
$ `vim /opt/seagate/ees-prvsnr/pillar/components/cluster.sls`  

    facts:
        node_1:
            fqdn: <node FQDN> (e.g. ees-node1.mero.colo.seagate.com)
            mgmt_if: <Management interface name> (e.g. mgmt0)
            data_if: <Data interface name> (e.g. data0)
            # Metadata drive
            metadata_device: <Metadata device> (e.g. /dev/sdb)
            # Data device
            data_device_1:  <Data device> (e.g. /dev/sdc)
            gateway_ip: <Gateway IP Address>
        node_2:
            fqdn: <node FQDN> (e.g. ees-node2.mero.colo.seagate.com)
            mgmt_if: <Management interface name> (e.g. mgmt0)
            data_if: <Data interface name> (e.g. data0)
            # Metadata device
            metadata_device:  <Metadata device> (e.g. /dev/sdb)
            # Data drive
            data_device_1:  <Data device> (e.g. /dev/sdc)
            gateway_ip: <Gateway IP Address>

### Set target release version to be installed
$ `cat <ees-prvsnr source>/pillar/components/release.sls`

       eos_release:
            target_build: sprint16

**OR**

Run script to set the release tag:

$ `python <ees-prvsnr source>/utils/deploy.py --release eos1-sprint16`

### Set haproxy configuration parameters
$ `cat <ees-prvsnr source>/pillar/components/haproxy.sls` 

    haproxy:
        nbproc: 4
        frontend:
            s3server:
                ssl_enabled: true
            s3authserver:
                ssl_enabled: true
        backend:
            s3server:
                ssl_enabled: false
            s3authserver:
                ssl_enabled: true

### Set sspl configuration parameters
$ `cat <ees-prvsnr source>/pillar/components/sspl.sls`

    sspl:
        role: gw


# Provisioning EOS Components
## Provision using salt highstate

$ `salt-call state.highstate`

### Bootstrap the cluster

$ `hctl mero bootstrap`

Check the cluster status

$ `watch -d hctl mero status`

Ensure all the services are in **online** state.
EOS Single node cluster is now ready to use.

## Provision individual EOS components one by one
To install individual EOS components one by one, follow these steps:

### Platform Setup  
To execute the basic pre-requisites to installation of EOS components, run:  
$ `salt-call state.apply components.system`  
This should setup the basic yum repos.

### SSPL Setup  

$ `salt-call state.apply components.sspl`  

### Mero Setup  
Follow these steps to Setup Mero:  

$ `salt-call state.apply components.mero`  

* Installing Mero Rpm Video.  
  * https://drive.google.com/drive/folders/1bOav7abzlzMPVOFD6-UeFCxSxGc76pOC  

### Halon Setup  

Follow these steps to Setup Halon (Mero setup is a pre-requisite for this step):  

$ `salt-call state.apply components.halon`  


### S3Server Setup  

Execute following steps:  

\# Generate SSL certs. To be executed on only one of the nodes (primary node).  

$ `salt-call state.apply components.s3server.build_ssl_cert_rpms`  
\# For Secondary node, copy certs from primary node  
$ `scp root@<node1>:/opt/seagate/stx-s3-*.rpm /opt/seagate`  

\# To be executed independently on each node  
$ `salt-call state.apply components.s3server`  

### Bootstrap the Cluster
At this point the cluster is ready for bootstrap.  

Execute command:  
$ `hctl mero bootstrap`  

Check status  
$ `watch -d hctl mero status`

**Ensure all the services are in **online** state.**
**EOS Single node cluster is now ready to use.**

## Teardown the components
Teardown the installed EOS components

**Execute the following command(s) to tear down the eos components one by one:**  

$ `salt-call state.apply components.s3server.teardown`

$ `salt-call state.apply components.halon.teardown`

$ `salt-call state.apply components.mero.teardown`

$ `salt-call state.apply components.sspl.teardown`

$ `salt-call state.apply components.system.teardown`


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
> $ `cd /opt/seagate/sspl/test`  
> $ `/opt/seagate/sspl/sspl_init`   
> $ `./run_tests.sh`  
>  Note: If you want to Reset `sspl` component use the command given below:  
	$ salt-call state.apply components.sspl.teardown

### Mero & Halon Sanity testing
$ `pdsh -w eos hctl mero status`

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
`$ m0create -S sanity_io.yaml -U`  
> Note: If you want to Reset `mero` component use the command given below:  
	$ salt-call state.apply components.mero.teardown  

### S3 Sanity Testing
* Create S3 IAM Account  
 $ `s3iamcli CreateAccount -n cloud -e cloud@seagate.com`

* Create S3 User Account  
$ `Enter Ldap User Id :   sgiamadmin`  
$ `Enter Ldap password :    ldapadmin`   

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
  
> Note: If you want to Reset `s3server` component use the command given below:  
	$ salt-call state.apply components.s3server.teardown