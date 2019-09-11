[[_TOC_]]

# Introduction
This page describes set-up of a basic EES configuration.

# Steps for single node installation on hardware

  Install CentOS (CentOS-7-x86_64-Minimal-1804.iso) on Hardware Node.

  ISO is available at  http://ci-storage.mero.colo.seagate.com/prvsnr/vendor/centos/7.5.1804.isos/

## Modify /etc/hosts entries in Deployed VM.
```
[root@eosnode-1 ees-prvsnr]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6

# Cluster
10.237.128.101 eosnode-1
10.237.128.101 s3.seagate.com sts.seagate.com iam.seagate.com eosnode-1

```
## Check hostname
Check if the hostname matches the hostname in command:  
$ `hostname -f`
If the hostname doesn't match the expected one, modify it using command:  
$ `hostnamectl set-hostname <fqdn>`  
E.g.  
$ `hostnamectl set-hostname eosnode-1.mero.colo.seagate.com`

## Check Minion_id
Check the `/etc/salt/minion_id` file for the SaltStack Minion ID.
This should be the same as one of the entries in **node_list** under `/opt/seagate/ees-prvsnr/pillar/components/cluster.sls`.
If the entry is found missing, update the file `/etc/salt/minion_id` with relevant minion ID.  
e.g  For single node cluster 
```
[root@eosnode-1 /]# cat /etc/salt/minion_id
eosnode-1
[root@eosnode-1 /]#
```
## Git clone latest Repo
```
#[root@eosnode-1 ]# cd /opt/seagate  
#rm -rf ees-prvsnr  
#[root@eosnode-1 seagate]# git clone ssh://git@gitlab.mero.colo.seagate.com:6022/eos/provisioner/ees-prvsnr.git
```
## Setup Repo prior running salt commands
```
  yum clean all
  yum update
  cd /opt/seagate/ees-prvsnr/
  /usr/bin/sh ./files/scripts/setup/bootstrap.sh
  salt-key -L
  less /etc/salt/minion_id
  salt-key -A -y
  salt 'eosnode-1' test.ping
```
## Install components step by step
```
  salt 'eosnode-1' state.apply components.system
  salt 'eosnode-1' state.apply components.sspl
  salt 'eosnode-1' state.apply components.eoscore
  salt 'eosnode-1' state.apply components.halon
  salt 'eosnode-1' state.apply components.s3server
  salt 'eosnode-1' state.apply components.post_setup
  watch -d hctl mero status
```