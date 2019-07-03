[[_TOC_]]
# Clone or download the latest ees-prvsnr git repository.
```
$ mkdir -p /opt/seagate
$ cd /opt/seagate
# For non-exsistent repo
$ git clone http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr.git
#OR
# For pre-existent repo
$ git fetch origin --tags --prune
$ git checkout -B <tag_name> tags/<tag_name>
```  

**OR**  

You may also download the tarball from [here](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/tree/master).
Click on the download button on top right corner for options.

Change to ees-prvsnr source directory
```
$ cd /opt/seagate/ees-prvsnr
```

# Feed the required cluster configuration (all components) using pillar data

 
If you don't have vagrant installed on your system, follow [this guide](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/Vagrant_Setup): 

**Update the pillar data**

Use deploy.py script to update the component wise user configurable data
The usage for deploy.py is:
```
usage: deploy.py [-h] [-i] [--release RELEASE] [--release-file RELEASE_FILE]

                 [--show-release-file-format] [--cluster-file CLUSTER_FILE]

                 [--show-cluster-file-format] [--sspl-file SSPL_FILE]

                 [--show-sspl-file-format] [--eoscore-file EOSCORE_FILE]

                 [--show-eoscore-file-format] [--haproxy-file HAPROXY_FILE]

                 [--show-haproxy-file-format]


```
# Provision the single node VM with target EOS release.

**Provide the target EOS release version (CI release build on Jenkins)**

If your host os has the python3 installed on it run following command to update the target EOS release version
```
$ /usr/bin/python3 ./utils/deploy.py --release <release_tag>
```

If your host OS doesn't have the Python installed, update following pillar file with target EOS release version.

```
$ cat ./pillar/components/release.sls 
eos_release:
    target_build: <release_tag>
```

Replace *<release_tag>* with the required release tag e.g. *ees1.0.0-PI.1-sprint1*

## Apply Component States
NOTE: For non-vagrant setup only. For vagrant, vagrant up executes the highstate.
Execute Salt formulae for component states:  
$ `salt-call state.highstate`
This setups the components in below order and bootstraps the cluster:
* components.system
* components.sspl
* components.mero
* components.halon
* components.s3server
* components.post_setup  [Bootstraps the cluster]  

## Bootstrap the cluster
<s>As part of vagrant up all the EOS components will be installed and configured on the node.</s>
Included as part of highstate.  

# Teardown the installed EOS components
**Execute the following command(s) to tearsown the eos components:**  
```
$ salt-call state.apply components.teardown
```  

**OR** each component individually  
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
