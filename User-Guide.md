[[_TOC_]]
# Clone the latest ees-prvsnr git repository.
```
$ cd /opt/seagate
$ git clone http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr.git
```

# OR you may also download the tarball from [here](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/tree/master) (click on the download button on top right corner for options)

# change to ees-prvsnr source directory e.g. `/opt/seagate/ees-prvsnr`
`$ cd /opt/seagate/ees-prvsnr`

# If your host os has the python installed run following command to update the EOS release
`$ python ./utils/deploy.py --release eos1-sprint16`

#If your host os doesn't has the python installed, update following pillar file with CI release version.

```
$ cat ./pillar/components/release.sls 
eos_release:
    target_build: eos1-sprint16
```

# Replace *eos1-sprint16* with the required release tag e.g. *ees1.0.0-PI.1-sprint1*

# Start Vagrant (this will also provision the node with all EOS components for the release tag updated in release.sls )
# Start vagrant node and change user to root  
$ `vagrant up ees-node1`  

# Login to vagrant
```
$ vagrant-ssh ees-node1` <username: vagrant, password: vagrant> 
$ sudo su  
```

# As part of vagrant up all the EOS components will be installed and configured on the node.
# Bootstrap the cluster
`$ hctl mero bootstrap`


# Provision Node
Execute the following command(s) to provision the node:  
`$ salt-call state.apply`