[[_TOC_]]

# Introduction

# Setup VirtualBox


# Setup Vagrant
Follow:
https://www.vagrantup.com/intro/getting-started/index.html

# Initialize EES
## Initalize
Create
1.  Create project folder:
`mkdir ~/projects && cd ~/projects`

1. Clone git repo for ees-prvsnr:  
`git clone http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/`  
`cd ~/projects/ees-prvsnr`

1. Add Vargrant box created for EES:  
`vagrant box add http://ci-storage.mero.colo.seagate.com/prvsnr/vendor/centos/vagrant.boxes/centos_7.5.1804.box --name centos_7.5.1804`

## Start VagrantBox
The ees setup comes with Vagrantfile configured to create a 2 node Vagrant setup. However, due to [limitation with iterations in Vagrantfile](https://www.vagrantup.com/docs/vagrantfile/tips.html), each node needs to be initialized independently:  
$ `vagrant up eosnode-1 eosnode-2`  

To connect to node console over ssh:  
$ `vagrant ssh eosnode-1`  
$ `vagrant ssh eosnode-2`  

For setting up S3Client VM node  
$ `vagrant up s3client`  
To connect to node console over ssh:  
$ `vagrant ssh s3client`  

## Synchronize code
To synchronize code in git repo on host (`~/projects/ees-prvsnr`) and `/opt/seagate/ees-prvsnr`:  
`vagrant rsync`

## Destroy Vagrantbox
To cleanup Vagrant setup with deletion of all created boxes and supported virtual hardware:  
`vagrant destroy -f eosnode-1 eosnode-2`

## Vagrant Videos
https://drive.google.com/drive/folders/1bOav7abzlzMPVOFD6-UeFCxSxGc76pOC