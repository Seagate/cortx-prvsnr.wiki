[[_TOC_]]
# Clone or download the latest ees-prvsnr git repository.
```
$ cd /opt/seagate
$ git clone http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr.git
```

OR you may also download the tarball from [here](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/tree/master) (click on the download button on top right corner for options)

Change to ees-prvsnr source directory
`$ cd /opt/seagate/ees-prvsnr`

# Provision the single node vagrant VM with target EOS release.

**Update the target EOS release version (CI release build on Jenkins)**

If your host os has the python installed on it run following command to update the target EOS release version
`$ python ./utils/deploy.py --release eos1-sprint16`

If your host os doesn't has the python installed, update following pillar file with target EOS release version.

```
$ cat ./pillar/components/release.sls 
eos_release:
    target_build: eos1-sprint16
```

Replace *eos1-sprint16* with the required release tag e.g. *ees1.0.0-PI.1-sprint1*


This will also provision the node with all EOS components for the release tag updated in release.sls

**Start vagrant node and change user to root**  
$ `vagrant up ees-node1`  

**Login to vagrant**
```
$ vagrant-ssh ees-node1` <username: vagrant, password: vagrant> 
$ sudo su  
```

**Bootstrap the cluster**

**Note**: As part of vagrant up all the EOS components will be installed and configured on the node.
```
$ hctl mero bootstrap
```


# Provision Node
Execute the following command(s) to provision the node:  
`$ salt-call state.apply`