[[_TOC_]]

# Introduction
This page describes set-up of a basic EES configuration.

# Steps for single node installation on hardware

  Install Centos on Hardware 

# Setup repo prior running salt commands
  ```
  yum clean all
  yum update
  cd /opt/seagate/ees-prvsnr/
  /usr/bin/sh ./files/scripts/setup/bootstrap.sh
  salt-key -L
  less /etc/salt/minion_id
  salt-key -A -y
  salt 'eosnode-1' test.ping
  salt 'eosnode-1' state.apply components.system
  salt 'eosnode-1' state.apply components.sspl
  salt 'eosnode-1' state.apply components.eoscore
  salt 'eosnode-1' state.apply components.halon
  salt 'eosnode-1' state.apply components.s3server
  salt 'eosnode-1' state.apply components.post_setup
  watch -d hctl mero status
  ```