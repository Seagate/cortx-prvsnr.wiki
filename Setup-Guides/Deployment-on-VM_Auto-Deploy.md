# Using auto-deploy to automatically provision single-node or dual-node VM

## General Instructions

**Note:** Recommended to use VMs created in CloudForms (https://ssc-cloud.colo.seagate.com/ui/service) 

1. Provision a VM using either CloudForms for VM web GUI or CloudForms for VM API commands (refer to [this document](https://seagatetechnology.sharepoint.com/sites/EOS.Lab/SitePages/SSC-API-Document.aspx) for the available commands and options). 
Minimal configuration for the VMs to emulate a real h/w scenario for LDRr1 (for each VM):
* 2 vCPU (or more)
* 3 network interfaces (mgmt, public data, direct connect)
* 8 GB RAM (or more)
* one virtual OS disk (could be two), at least 10 GB large
* eight 10 GB (or more) virtual disks per node - note, these are in addition to the OS disk
* OS: RedHat 7.7 or CentOS


2. Download and Run `cortx-prereqs.sh` on Both Nodes   
To download   
```curl 'https://raw.githubusercontent.com/Seagate/cortx-prvsnr/dev/cli/src/cortx-prereqs.sh?token=APDJ4PE6CS4K3SCQ7TCTQ4C7GJG4O' -o cortx-prereqs.sh; chmod a+x cortx-prereqs.sh```   
To run 
`sh cortx-prereqs.sh` for Cent-OS VMs, `sh cortx-prereqs.sh --disable-sub-mgr` for Rhel VMs   
**Note:** If above link is not accessible, Generate new one based on the branch, use that for deployment   

3. Download auto-deploy-vm script:   
To download   
```curl 'https://raw.githubusercontent.com/Seagate/cortx-prvsnr/dev/cli/src/auto-deploy-vm?token=APDJ4PEM5FO3RQ2OE7MKYGS7GJG7A' -o auto-deploy-vm; chmod a+x auto-deploy-vm```   
**Note:** If above link is not accessible, Generate new one based on the branch, use that for deployment   

4. The script supports the following arguments:

```
[root@ssc-vm-0375 ~]# sh auto-deploy-vm -h
Usage:

For Dual Node:
sh auto-deploy-vm -s <secondary node hostname (srvnode-2)> -p <password for sec node> \
                -t <target build url for CORTX> [ -C <data_vip_ip_address> -M <mgmt_vip_ip_address> \
                -i <private_direct_connect_local_ip_address> -I <private_direct_connect_remote_ip_address>]

For Single Node:
sh auto-deploy-vm -S -t <target build url for CORTX> [ -C <data_vip_ip_address> -M <mgmt_vip_ip_address> \
                -i <private_direct_connect_local_ip_address> ]

Required Arguments:
   -s    <secondary node  FQDN of the secondary node in the dual-node cluster. 
          hostname>       Only applicable to dual-node provisioning

   -p    <password>       Root password for the secondary node.
                          Only applicable to dual-node provisioning

   -t    <target build    URL of the CORTX build you'd like to install
          url for CORTX>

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

The list is available in this spreadsheet: [CORTX-LCO-VM-StaticIP-List](https://seagatetechnology-my.sharepoint.com/:x:/g/personal/pradeep_gothoskar_seagate_com/EVcIzfOMhPZLl_0QAzCcAr0BTqDEMRmbh5lGwVjzrDHn5g?e=4%3AY1MuCV&at=9)

Each developer has 4 hostnames/IP addresses assigned to him/her. The developers **MUST** use the assigned IPs.

## Known caveats and limitations
1. The command must be run from the primary node in the cluster.
2. You must be root or use `sudo` to run the command.
3. Ensure the setup is clean and no cortx rpms are installed.
4. For SSC RedHat VMs currently all ips are assigned by DHCP.

## Examples

For Dual Node:
```
# sh auto-deploy-vm -s ssc-vm-c-810.colo.seagate.com -p seagate -t http://ci-storage.mero.colo.seagate.com/releases/eos/github/release/rhel-7.7.1908/2708/prod/   
```

For Single Node:
```
# sh auto-deploy-vm -S -t http://ci-storage.mero.colo.seagate.com/releases/eos/github/release/rhel-7.7.1908/2708/prod/   
```

**Repo Link:**   
Choose the build from below link and use it for deployment.     
http://ci-storage.mero.colo.seagate.com/releases/eos/github/release/rhel-7.7.1908/


## Optional Configuration and S3 sanity test :   
* salt 'srvnode-1' state.apply components.s3clients
* sh /opt/seagate/cortx/s3/scripts/s3-sanity-test.sh

## Default LDAP credentials:
* salt-call pillar.get openldap:iam_admin:secret --output=newline_values_only | xargs salt-call lyveutil.decrypt openldap

## Known Issues:   
[[Known-Issues-for-VM-Deployment]]
