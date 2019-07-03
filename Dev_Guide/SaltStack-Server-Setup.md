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

# Teardown the installed EOS components one by one

**Execute the following command(s) to tear down the eos components one by one:**  

$ `salt-call state.apply components.s3server.teardown`

$ `salt-call state.apply components.halon.teardown`

$ `salt-call state.apply components.mero.teardown`

$ `salt-call state.apply components.sspl.teardown`

$ `salt-call state.apply components.system.teardown`
