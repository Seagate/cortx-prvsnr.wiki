[[_TOC_]]

# Start Vagrant
Start vagrant node and change user to root  
$ `vagrant up ees-node1`  
$ `sudo su`  

# Provision Node
Execute the following command(s) to provision the node:  
$ `salt-call state.apply`