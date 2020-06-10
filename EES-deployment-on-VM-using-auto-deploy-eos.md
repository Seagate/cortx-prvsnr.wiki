# Using auto-deploy to automatically provision single- or dual-node VM

## General Instructions

1. Provision a VM using either CloudForms for VM web GUI or CloudForms for VM API commands (refer to [this document](https://seagatetechnology-my.sharepoint.com/:w:/r/personal/trent_geerdes_seagate_com/_layouts/15/Doc.aspx?sourcedoc=%7B0f7bdaf9-bbcf-49c1-bbea-73db84f42e51%7D&action=view&wdAccPdf=0&wdparaid=5) for the available commands and options)

2. Download auto-deploy script from:

`http://ci-storage.mero.colo.seagate.com/releases/eos/uploads/prvsnr_uploads/auto-deploy-eos-vm.sh`   
ex: `wget http://ci-storage.mero.colo.seagate.com/releases/eos/uploads/prvsnr_uploads/auto-deploy-eos-vm.sh`

3. The script supports the following arguments:

```
[root@ssc-vm-0375 ~]# sh auto-deploy-eos-vm.sh -h
Usage:

For Dual Node:
sh auto-deploy-eos-vm.sh -s <secondary node hostname (srvnode-2)> -p <password for sec node> \
                -t <target build url for EOS> [ -C <data_vip_ip_address> -M <mgmt_vip_ip_address> \
                -i <private_direct_connect_local_ip_address> -I <private_direct_connect_remote_ip_address>]

For Single Node:
sh auto-deploy-eos-vm.sh -S -t <target build url for EOS> [ -C <data_vip_ip_address> -M <mgmt_vip_ip_address> \
                -i <private_direct_connect_local_ip_address> ]

Required Arguments:
   -s    <secondary node  FQDN of the secondary node in the dual-node cluster. 
          hostname>       Only applicable to dual-node provisioning

   -p    <password>       Root password for the secondary node.
                          Only applicable to dual-node provisioning

   -t    <target build    URL of the CORTX build you'd like to install
          url for EOS>

   -S                     Single-node provisioning. Only applicable to single-node deployment

Optional Arguments:
   -C    <Hostname/IP>    Hostname/IP address for Public Data n/w interface.
                          This IP will be assigned to the n/w interface
                          provided with -C option.
                          If you do not provide this ip, cluster_ip will consider it as null

   -M    <Hostname/IP>    Hostname/IP address for Management n/w interface.
                          This IP will be assigned to the n/w interface
                          provided with -M option.
                          If you do not provide this ip, cluster_ip will consider it as null

   -i    <IP ADDRESS>     IP address for pvt data n/w interface name on node-1.
                          This IP will be assigned to the eth1 n/w interface.
                          if you do not provide this ip,pvt_ip_addr will consider as null

   -I    <IP ADDRESS>     IP address for pvt data n/w interface name on node-2,
                          This IP will be assigned to the eth1 n/w interface name.
                          if you do not provide this ip,pvt_ip_addr will consider as null

```

## Where do I get information about VIPs and private IPs that I can use for VMs?

When provisioning VMs in LCO lab, you must use assigned IP addresses and/or hostnames.

The list is available in this spreadsheet: [EOS-LCO-VM-StaticIP-List](https://seagatetechnology-my.sharepoint.com/:x:/g/personal/pradeep_gothoskar_seagate_com/EVcIzfOMhPZLl_0QAzCcAr0BTqDEMRmbh5lGwVjzrDHn5g?e=4%3AY1MuCV&at=9)

Each developer has 4 hostnames/IP addresses assigned to him/her. The developers **MUST** use the assigned IPs.

## Known caveats and limitations
1. The command must be run from the primary node in the cluster.
2. You must be root or use `sudo` to run the command.
3. Ensure the setup is clean and no eos rpms are installed.
4. Ensure that `/root/.ssh` directory is empty.

## Examples

For Dual Node:
```
# sh auto-deploy-eos-vm.sh -s ssc-vm-c-810.colo.seagate.com -p seagate -C eos-s3-vip-vm-xxx.eos.colo.seagate.com \
 -M eos-mgmt-vip-xxx.colo.seagate.com -i 192.168.252.125 -I 192.168.253.125 \
 -t http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/2023/
```

For Single Node:
```
# sh auto-deploy-eos-vm.sh -S -C eos-s3-vip-vm-xxx.eos.colo.seagate.com -M eos-mgmt-vip-xxx.colo.seagate.com \
 -i 192.168.252.125 -t http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/2023/
```