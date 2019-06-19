[[_TOC_]]
# Clone or download the latest ees-prvsnr git repository.
```
$ mkdir -p /opt/seagate
$ cd /opt/seagate
# For non-exsistent repo
$ git clone http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr.git
#OR
# For pre-existent repo
$ git fetch origin --all --tags --prune
$ git checkout -B <tag_name> tags/<tag_name>
```
**OR** 
You may also download the tarball from [here](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/tree/master).
Click on the download button on top right corner for options.

Change to ees-prvsnr source directory
```
$ cd /opt/seagate/ees-prvsnr
```

# Provision the single node vagrant VM with target EOS release.
If you don't have vagrant installed on your system, follow [this guide](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/Vagrant_Setup): 

**Provide the target EOS release version (CI release build on Jenkins)**

If your host os has the python installed on it run following command to update the target EOS release version
```
$ python ./utils/deploy.py --release eos1-sprint16
```

If your host os doesn't has the python installed, update following pillar file with target EOS release version.

```
$ cat ./pillar/components/release.sls 
eos_release:
    target_build: eos1-sprint16
```

Replace *eos1-sprint16* with the required release tag e.g. *ees1.0.0-PI.1-sprint1*

**Start vagrant node and change user to root**  
This will also provision the node with all EOS components for the release tag updated in release.sls

```
$ vagrant up ees-node1 
```
**Login to the vagrant node**
```
$ vagrant-ssh ees-node1` <username: vagrant, password: vagrant> 
$ sudo su  
```

**Bootstrap the cluster**

**Note**: As part of vagrant up all the EOS components will be installed and configured on the node.
```
$ hctl mero bootstrap
```


# Teardown the installed EOS components

**Execute the following command(s) to tearsown the eos components one by one:**  
```
$ salt-call state.apply components.s3server.teardown
$ salt-call state.apply components.halon.teardown
$ salt-call state.apply components.mero.teardown
$ salt-call state.apply components.sspl.teardown
$ salt-call state.apply components.system.teardown
```

# Install the EOS components with different target release on the vagrant VM
**To install all the EOS components from specific CI build release**

```
$ python ./utils/deploy.py --release ees1.0.0-PI.1-sprint1
$ salt-call state.highstate
$ hctl mero bootstrap
```
**OR**

**You can also install the specific component**.

**Note**: Following is the recommended sequence as per the dependencies. 

```
$ salt-call state.apply components.system
$ salt-call state.apply components.sspl
$ salt-call state.apply components.mero
$ salt-call state.apply components.halon
$ salt-call state.apply components.s3server
```
