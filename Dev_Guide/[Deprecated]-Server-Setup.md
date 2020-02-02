[[_TOC_]]

# Provisioner supported platforms
There are currently 3 platforms being used to test the Provisioner:
*  Hardware
*  Vagrant
*  VMWare ESXi

## Hardware
Setup eos-prvsnr using the cli rpm from:
*  Latest [eos-prvsnr-cli.rpm](http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/provisioner/last_successful/eos-prvsnr-cli-1.0.0-85_git4d9b70a_el7.x86_64.rpm)  
**OR**  
*  Appropriate sprint tag. E.g. http://ci-storage.mero.colo.seagate.com/releases/eos/ees1.0.0-PI.<PI_number>-sprint<sprint_number>/

Once the CLI rpm is installed, follow the [CLI Guide](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guides/CLI)

> NOTE: If you are the adventurous kind and wish to take things into your own hand, try:
> http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guides/User-Guide-for-Provisioning-EES-stack-using-RE-ISO-on-Hardware

## Vagrant
To setup Vagrant environment refer: http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/Vagrant-Setup

## VMWare ESXi
If you are executing eos-provisioner on ESXi, kindly consider: [User-Guide-for-Provisioning-EES-stack-using-OVA](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guides/User-Guide-for-Provisioning-EES-stack-using-OVA)

# Generate the required cluster configuration using configure-eos.py script
Follow the steps mentioned for  
[CLI](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guides/CLI#configure-eos)  
**OR**  
~~[Legacy way](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guides/Provisioner#configure-the-components-using-yaml-file-as-input)~~


# Provisioning EOS Components
## Provision entire system at once

$`salt-key -A -y`  

$ `salt '*' state.highstate`  

Check the cluster status  

$ `watch -d hctl mero status`  

_NOTE: An unknown issue is causing HAProxy service to fail post bootstrap. Ensure the service is running, else start the service using command `systemctl start haproxy`._

Ensure all the services are in **online** state.
EOS Single node cluster is now ready to use.

## Provision individual EOS components individually
To install individual EOS components one by one, follow these steps:

### SaltStack Setup
On primary node, install `salt-master` and `salt-minion`
On non-primary node, stall `salt-minion` only.  

NOTE: It is recommended to install **eos-prvsnr-cli** from http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/provisioner/last_successful/  
E.g. `yum install -y http://ci-storage.mero.colo.seagate.com/releases/eos/components/dev/provisioner/last_successful/eos-prvsnr-cli-1.0.0-87_git4da24c1_el7.x86_64.rpm`

Use setup provisioner script from the CLI suite:
http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/blob/master/cli/README.md#shell-scripts

### Configure Cluster Information
Cluster information is stored in Salt pillar file cluster.sls.
Use [configure-eos](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/blob/master/cli/README.md#shell-scripts) to update the cluster information in the pillar file.

### Platform Setup  
To execute the basic pre-requisites to installation of EOS components, run:  
$ `salt '*' state.apply components.system`  
This should setup the basic yum repos.

### SSPL Setup  
$ `salt '*' state.apply components.sspl`  

### Mero Setup  
Follow these steps to Setup Mero:  

$ `salt '*' state.apply components.eoscore`  

* Installing Mero Rpm Video.  
  * https://drive.google.com/drive/folders/1bOav7abzlzMPVOFD6-UeFCxSxGc76pOC  

### Halon Setup   
Follow these steps to Setup Halon (Mero setup is a pre-requisite for this step):  
$ `salt '*' state.apply components.halon`  

### S3Server Setup  
Execute following steps:  
\# Generate SSL certs. To be executed on only one of the nodes (primary node).  
$ `salt 'eosnode-1' state.apply components.s3server.build_ssl_cert_rpms`  

\# For Secondary node, copy certs from primary node  
$ `salt 'eosnode-2' state.apply components.s3server.build_ssl_cert_rpms`  

\# Setup HAProxy  
$ `salt '*' state.apply components.ha.haproxy`

\# Setup OpenLDAP  
$ `salt '*' state.apply components.misc.openldap`

\# To be executed independently on each node  
$ `salt '*' state.apply components.s3server`  

### Setup CSM  
$ `salt '*' state.apply components.csm`

### Bootstrap the Cluster
At this point the cluster is ready for bootstrap.  
Execute command:  
$ `salt '*' state.apply components.post_setup`  

Check status  
$ `watch -d hctl mero status`
```
Cluster disposition: ONLINE
  cluster info:
    SNS pool:   0x6f00000000000001:0x20 "default"
    DIX pool:   0x6f00000000000001:0x2d
    profile:    0x7000000000000001:0x35
    Filesystem stats:
      Total space:    1,073,741,824
      Free space:     1,073,741,824
      Total segments:   537,888,064
      Free segments:    537,750,200

Hosts:
  [   online] 0x6e00000000000001:0x6    eosnode-1
  [   online] 0x7200000000000001:0xa      172.19.10.101@tcp:12345:34:101 halon (RC)
  [   online] 0x7300000000000001:0xb        CST_HA
  [   online] 0x7300000000000001:0xc        CST_RMS
  [   online] 0x7200000000000001:0xd      172.19.10.101@tcp:12345:44:101 confd
  [   online] 0x7300000000000001:0xe        CST_CONFD
  [   online] 0x7300000000000001:0xf        CST_RMS (principal)
  [   online] 0x7200000000000001:0x10     172.19.10.101@tcp:12345:41:401 ioservice
  [   online] 0x7300000000000001:0x11       CST_RMS
  [   online] 0x7300000000000001:0x12       CST_IOS
  [   online] 0x7300000000000001:0x13       CST_SNS_REP
  [   online] 0x7300000000000001:0x14       CST_SNS_REB
  [   online] 0x7300000000000001:0x15       CST_ADDB2
  [   online] 0x7300000000000001:0x16       CST_CAS
  [   online] 0x7300000000000001:0x17       CST_ISCS
  [   online] 0x7200000000000001:0x18     172.19.10.101@tcp:12345:41:303 s3server
  [   online] 0x7300000000000001:0x19       CST_RMS
  [   online] 0x7200000000000001:0x1a     172.19.10.101@tcp:12345:41:304 s3server
  [   online] 0x7300000000000001:0x1b       CST_RMS
  [   online] 0x7200000000000001:0x1c     172.19.10.101@tcp:12345:41:305 s3server
  [   online] 0x7300000000000001:0x1d       CST_RMS
  [   online] 0x7200000000000001:0x1e     172.19.10.101@tcp:12345:41:306 s3server
  [   online] 0x7300000000000001:0x1f       CST_RMS
```

**Ensure all the services are in **online** state.**
**EOS Single node cluster is now ready to use.**

# Teardown the installed EOS components
Teardown allows user to remove components and cleanup what had been setup as part of provisioning.
This could be achieved either for entire system or for each component individually.

# Teardown all components at once
To teardown all components i.e. entire system at once, execute  
$ `salt '*' state.apply components.teardown`

## Teardown the installed EOS components individually

**Execute the following command(s) to tear down the eos components one by one:**  

$ `salt '*' state.apply components.halon.teardown`

$ `salt '*' state.apply components.haproxy.teardown`

$ `salt '*' state.apply components.openldap.teardown`

$ `salt '*' state.apply components.s3server.teardown`

$ `salt '*' state.apply components.eoscore.teardown`

$ `salt '*' state.apply components.sspl.teardown`

$ `salt '*' state.apply components.system.teardown`
