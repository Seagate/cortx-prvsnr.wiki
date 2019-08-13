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

`$ cd /opt/seagate/ees-prvsnr`

If you don't have vagrant installed on your system, follow this guide: [Vagrant Setup](http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr/wikis/Dev_Guide/Vagrant-Setup) 


# Generate the required cluster configuration using configure-eos.py script

~~NOTE: configure-eos.py uses python3.6 and pyYaml version needed is 5.1 and above.  
Use following commands to upgrade the pyYaml version:~~  
~~### Update pyYaml to 5.1.1 version~~

>~~[root@ees-node1 ~]# yum install python36-pip  
>[root@ees-node1 ~]# pip3 install pyyaml --upgrade~~

~~Check the yaml version:~~  
>~~[root@ees-node1 ~]# python3~~  
>~~Python 3.6.8 (default, Apr 25 2019, 21:02:35)~~  
>~~[GCC 4.8.5 20150623 (Red Hat 4.8.5-36)] on linux~~  
>~~Type "help", "copyright", "credits" or "license" for more information.~~  
>~~\>\>\> import yaml~~  
>~~\>\>\> yaml.__version__~~  
>~~'5.1.1'~~  
>~~\>\>\> exit()~~  

Provisioner uses Salt Pillar data to set the user configurable parameters for all components.
Component wise pillar data is kept in salt state files at: `/opt/seagate/ees-prvsnr/pillar/components/*.sls`


To configure the components the configure-eos.py script interface is provided as directly modifying the pillar data at above location is not recommended.
 
### Update the pillar data (user configurable parameters)

Use `/opt/seagate/ees-prvsnr/utils/configure-eos.py` script to update the component wise user configurable data

The usage for `configure-eos.py` is:

```
[root@ees-node1 ees-prvsnr]# ./utils/configure-eos.py --help
usage: configure-eos.py [-h] [-i]
                 {all,cluster,eoscore,haproxy,release,s3client,s3server,sspl}
                 ...

Provisioner script for single node

positional arguments:
  {all,cluster,eoscore,haproxy,release,s3client,s3server,sspl}
                        Specifies component for which the static provisioning
                        data is to be updated.
    all                 Iterate over all modules.
    cluster             modify provisioning data for cluster config.
    eoscore             modify provisioning data for eoscore config.
    haproxy             modify provisioning data for haproxy config.
    release             modify provisioning data for release config.
    s3client            modify provisioning data for s3client config.
    s3server            modify provisioning data for s3server config.
    sspl                modify provisioning data for sspl config.

optional arguments:
  -h, --help            show this help message and exit
  -i, --interactive     interactive mode, overrides the command line
                        arguments.
[root@ees-node1 ees-prvsnr]# 

```

### Interactive mode

'-i' argument is for the interactive mode. If used, the script will prompt for all configurable parameters one by one. The entered data will be stored as a pillar data and provisioner will use it to configure the actual components. 

e.g. To update s3server pillar data using interactive mode:
```
[root@ees-node1 ees-prvsnr]# ./utils/configure-eos.py -i s3server

Accepting interactive inputs for pillar/s3server.sls. Press any key to continue...
Reuse the port for s3server? (true/false)(False): 
Enter the bind address for ipv4 (0.0.0.0): 
Enter the bind address for ipv6 (None): 
Enter bind port for s3server (8081): 
Enter the endpoint for s3 (s3.seagate.com): 
Enter the regional endpoints for s3 (['s3-us-west-2.seagate.com', 's3-us.seagate.com', 's3-europe.seagate.com', 's3-asia.seagate.com']): 
Enter the read ahead multiple (1): 
Do you want to enable ssl for s3 server (true/false)? (False): true
Do you want to enable performance stats for s3 server (0/1)? (0): 1
Enter the logging mode for s3 server (DEBUG, INFO, WARN, ERROR, FATAL) (DEBUG): INFO
Do you want to enable buffering during logging? (False): 
Do you want to enable ssl for s3 auth server? (True): False
Enter ip address for s3 auth server (for ipv6 use following format: ipv6:::1)(ipv4:127.0.0.1): 
Enter the port for s3 auth server to be used for https requests (9086): 9086
Do you want to enable the Stats feature (true/false)? (False): false
Enter Statsd server IP address: (127.0.0.1): 
Enter Statsd server IP port (8125): 
Provide the path of the yaml input file for White list of Stats metrics to be published to the backend (/opt/seagate/s3/conf/s3stats-whitelist.yaml): 
Do you want to configure Clovis parameters? 'no' will set the defaults. (yes/no): 
Do you want to configure libevent parameters? 'no' will set the defaults. (yes/no): 
[root@ees-node1 ees-prvsnr]#
```

**Provide the target EOS release version (CI release build on Jenkins)**

For providing the target release version, use `release` module of configure-eos.py script, the '--release' argument of `release` module can be used at CLI as shown below: 

```
$ /usr/bin/python3 ./utils/configure-eos.py release --release ees1.0.0-PI.1-sprint2
```
This will update the release pillar data to set target release version to ees1.0.0-PI.1-sprint2

### Configure the components using yaml file as input

If interactive mode is not preferred the pre populated yaml file can be provided as input to the configure-eos script. 
See the component wise help to know the options available : 

```
[vagrant@ees-node1 ees-prvsnr]$ ./utils/configure-eos.py cluster --help
usage: configure-eos.py cluster [-h] [--cluster-file CLUSTER_FILE]
                         [--show-cluster-file-format]

optional arguments:
  -h, --help            show this help message and exit
  --cluster-file CLUSTER_FILE
                        Yaml file with cluster configs
  --show-cluster-file-format
                        Display Yaml file format for cluster configs
[vagrant@ees-node1 ees-prvsnr]$
```
So, to the yaml file format for the specific component the '--show-component-file-format' option can be used.
e.g.
To see the file format to be created for 'cluster' pillar configuration


```
[vagrant@ees-node1 utils]$ python36 ./configure-eos.py  cluster --show-cluster-file-format
facts:
    node_1:
        data_device_1: /dev/sdc
        data_if: data0
        fqdn: ees-node1
        gateway_ip: 10.230.160.1
        metadata_device: /dev/sdb
        mgmt_if: mgmt0
        primary: true
    node_2:
        data_device_1: /dev/sdc
        data_if: data0
        fqdn: ees-node2
        gateway_ip: 10.230.160.1
        metadata_device: /dev/sdb
        mgmt_if: mgmt0
        primary: false

```
To update the metadata_device from /dev/sdb to /dev/sdd, create a yaml file in above format
`$ /usr/bin/python3 ./utils/configure-eos.py --show-cluster-file-format > /tmp/cluster.yaml'
Open the file and change /dev/sdb to /dev/sdd & run the command again with updated file as an input:

`$ /usr/bin/python3 ./utils/configure-eos.py cluster --cluster-file /tmp/cluster.yaml`

The pillar file for cluster configuration will be updated. The pillar file is located at `<ees-prvsnr src>/pillar/components/cluster.sls`

Similarly for other components, the yaml file can be created and fed to the configure-eos.py script to generate the pillar data for that particular component.

# Provision & bootstrap the Cluster
### Apply Component States
NOTE: For non-vagrant setup only. For vagrant, the `vagrant up` command executes the highstate and provisions the cluster.  

~~Run This command before running `salt-call state.highstate`~~  
~~$ `salt-call saltutil.clear_cache`~~  

Execute Salt formulae for component states:  
$ `salt-call state.highstate`

This setups the components in below order and bootstraps the cluster:
* components.system
* components.sspl
* components.eoscore  
* components.halon
* components.s3server
* ~~components.post_setup  [Bootstraps the cluster]~~  

### Bootstrap the Cluster
$ `salt-call state.apply components.post_setup`


# Teardown the installed EOS components
**Execute the following command(s) to tear down the eos components:**  
```
$ salt-call state.apply components.teardown
```  

**OR** each component individually  
```
$ salt-call state.apply components.halon.teardown
$ salt-call state.apply components.s3server.teardown
$ salt-call state.apply components.eoscore.teardown
$ salt-call state.apply components.sspl.teardown
$ salt-call state.apply components.system.teardown
```  

# Install the EOS components with different target release on the vagrant VM
**To install all the EOS components from specific CI build release**  

```
$ python ./utils/configure-eos.py --release ees1.0.0-PI.1-sprint1
$ salt-call state.highstate
$ salt-call state.apply components.post_setup  
```  
**OR**  

**You can also install the specific component**.  

**Note**: Following is the recommended sequence as per the dependencies. 
```
$ salt-call state.apply components.system
$ salt-call state.apply components.sspl
$ salt-call state.apply components.eoscore  
$ salt-call state.apply components.halon
$ salt-call state.apply components.s3server
$ salt-call state.apply components.post_setup  
```
