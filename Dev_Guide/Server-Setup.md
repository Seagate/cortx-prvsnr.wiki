[[_TOC_]]

Before proceeding with Server setup refer to:  
* ~~[Vagrant Setup](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User_Guide/Vagrant_Setup)~~
* [SaltStack Setup](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/SaltStack-Setup)

# Generate the required cluster configuration using configure-eos.py script
Follow the steps mentioned [here](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/User-Guide#generate-the-required-cluster-configuration-using-configure-eos.py-script)

# Provisioning EOS Components
## Provision entire system at once

$ `salt-call state.highstate`  

Check the cluster status

$ `watch -d hctl mero status`  

_NOTE: An unknown issue is causing HAProxy service to fail post bootstrap. Ensure the service is running, else start the service using command `systemctl start haproxy`._

Ensure all the services are in **online** state.
EOS Single node cluster is now ready to use.

## Provision individual EOS components individually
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

# Teardown the installed EOS components
Teardown allows user to remove components and cleanup what had been setup as part of provisioning.
This could be achieved either for entire system or for each component individually.

# Teardown all components at once
To teardown all components i.e. entire system at once, execute  
$ `salt-call state.apply components.teardown`

## Teardown the installed EOS components individually

**Execute the following command(s) to tear down the eos components one by one:**  

$ `salt-call state.apply components.halon.teardown`

$ `salt-call state.apply components.s3server.teardown`

$ `salt-call state.apply components.mero.teardown`

$ `salt-call state.apply components.sspl.teardown`

$ `salt-call state.apply components.system.teardown`
