# Setup Cluster - Provisioner CLI Commands

`setup_cluster` CLI command will setup Salt and Provisioner on the nodes.
Salt configuration will have multi-master support to recover/replace a node, if failed. 

# Steps: Setup Cluster:  

1. Run eos-install-prereqs script on both nodes

      `curl http://ci-storage.mero.colo.seagate.com/releases/eos/uploads/prvsnr_uploads/eos-install-prereqs.sh | bash -s no-reboot`

1. Identify primary node and run below commands on primary node

1. Clone provisioner repository 

      `git clone --branch release https://github.com/Seagate/cortx-prvsnr.git`

1. Install provisioner api

  `pip3 install -e CLONED_REPO_PATH/cortx-prvsnr/api/python`

1. Verify provisioner version (0.26.0 and above)

  `provisioner --version`
1. Update required details in `CLONED_REPO_PATH/pillar/components/samples/config.ini`
   Optional input : `primary_data_ip , secondary_data_ip` remaining data from config.ini is mandatory.

2. Run setup_cluster provisioner cli command

  `provisioner setup_cluster --console-formatter full --logfile --logfile-filename ./setup.log --source local --srvnode1 fqdn1/hostname --srvnode2 fqdn2/hostname --config-path CLONED_REPO_PATH/pillar/components/samples/config.ini --ha`

  Below are some advanced options:

  1. --target-build: Specify build to use for setup. Default is last_successful. <br />
    E.g.: `provisioner setup_cluster --console-formatter full --logfile --logfile-filename ./setup.log --source local \
      --srvnode1 fqdn1/hostname --srvnode2 fqdn2/hostname --ha --taget-build 'github/release/rhel-7.7.1908/2685/'`

  1. --update: Update current configuration. 

  1. --local-repo: Cloned repository path. (Specify if `local repo is undefined` error occurs)

1. Once setup_cluster command is executed successfully, verify salt master setup on both nodes

  1. `salt '*' test.ping`<br />
  1. `salt '*' pillar.get release` <br />
  1. `salt '*' grains.get node_id`

1. If you have not passed `--config-path` param in command then 
   Update below fields in /opt/seagate/cortx/provisioner/cluster.sls
        
   cluster IP :

  `provisioner pillar_set cluster/cluster_ip \"CLUSTER_IP\"`

   mgmt_vip :

  `provisioner pillar_set cluster/mgmt_vip \"MGMT_IP\"`

   bmc : 

  `provisioner pillar_set cluster/srvnode-1/bmc/secret \"BMC_SECRET\"` <br />
  `provisioner pillar_set cluster/srvnode-1/bmc/user \"BMC_USER\"`<br />
  `provisioner pillar_set cluster/srvnode-2/bmc/secret \"BMC_SECRET\"`<br />
    `provisioner pillar_set cluster/srvnode-2/bmc/user \"BMC_USER\"`

   data interface :

  `provisioner pillar_set cluster/srvnode-1/network/data_nw/iface [\"FIRST_DATA_INTERFACE\",\"SECOND_DATA_INTERFACE\"]`<br />
  `provisioner pillar_set cluster/srvnode-2/network/data_nw/iface [\"FIRST_DATA_INTERFACE\",\"SECOND_DATA_INTERFACE\"]`

   data interface ip :

  `provisioner pillar_set cluster/srvnode-1/network/data_nw/ipaddr \"DATA_NW_IP\"`<br />
  `provisioner pillar_set cluster/srvnode-2/network/data_nw/ipaddr \"DATA_NW_IP\"`
      
1. Update below fields in storage_enclosure.sls

   primary ip:

  `provisioner pillar_set storage_enclosure/controller/primary_mc/ip \"PRIMARY_MC_IP\"`

   secondary ip :

  `provisioner pillar_set storage_enclosure/controller/secondary_mc/ip \"SECONDARY_MC_IP\"`

   controller secret key :

  `provisioner pillar_set storage_enclosure/controller/secret \"CONROLLER_SECRET\"`

   controller user name:

  `provisioner pillar_set storage_enclosure/controller/user \"CONTROLLER_USERNAME\"`
    
1. Run deploy command to deploy cortx software stack.

   `./opt/seagate/cortx/provisioner/cli/src/deploy -v`


## Known issues:  
1. Execution hung at firewall configuration, rerun the command to resolve issue.
  Reason: Gluster is stable with salt=30001 version but with this version minion node stops responding sometimes. 
        Glusterfs will be replaced with rsync soon.
  
**NOTE:** Only local repo option is supported for provisioner installation, rpm's are not yet supported.


# Node Replacement  

**replace_node** CLI command helps to recover/replace node from failed state 

## Prerequisites: 
1. At least one node must be in healthy state (salt master should be running)

## Steps: Run Replace Node

1. Run replace_node provisioner cli command on healthy node
  `provisioner replace_node --node-id SRVNODE1/SRVNODE2`

2. Once the command is executed successfully check salt setup on the failed node:
  `salt '*' test.ping`