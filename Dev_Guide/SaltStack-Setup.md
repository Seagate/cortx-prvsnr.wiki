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

