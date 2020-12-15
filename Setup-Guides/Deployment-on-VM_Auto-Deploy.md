# Using auto-deploy to automatically provision single-node or dual-node VM

NOTE: This method is deprecated, please use these steps: [Auto-Deploy-VM-Provisioner-CLI-Commands](Auto-Deploy-VM-Provisioner-CLI-Commands).

## General Instructions

**Note:** Recommended to use VMs created in CloudForms (https://ssc-cloud.colo.seagate.com/ui/service) 

1. Provision a VM using either CloudForms for VM web GUI or CloudForms for VM API commands (refer to [this document](https://seagatetechnology.sharepoint.com/sites/EOS.Lab/SitePages/SSC-API-Document.aspx) for the available commands and options). 

The minimal configuration for the VMs to emulate a real h/w scenario for LDRr1 (for each VM):
* 2 vCPU (or more)
* 3 network interfaces (mgmt, public data, direct connect)
* 8 GB RAM (or more)
* one virtual OS disk (could be two), at least 10 GB large
* eight 10 GB (or more) virtual disks per node - note, these are in addition to the OS disk
* OS: RedHat 7.8 or CentOS 7.8

## Known caveats and limitations:
* Set root password if not configured already
* Ensure the VM have 3 network interfaces
* The command must be run from the primary node in the cluster.
* You must be root or use `sudo` to run the command.
* Ensure the setup is clean and no cortx rpms are installed.
 
2. Download and Run `cortx-prereqs.sh` on Both Nodes   
To download   
```curl 'https://raw.githubusercontent.com/Seagate/cortx-prvsnr/cortx-1.0/cli/src/cortx-prereqs.sh' -o cortx-prereqs.sh; chmod a+x cortx-prereqs.sh```   
To run 
`sh cortx-prereqs.sh` for Cent-OS VMs, `sh cortx-prereqs.sh --disable-sub-mgr -t <URL to Cortx release repository>` for Rhel VMs   
**Note:** If above link is not accessible, Generate new one based on the branch, use that for deployment   

3. Download auto-deploy-vm script:   
To download   
```curl 'https://raw.githubusercontent.com/Seagate/cortx-prvsnr/pre-cortx-1.0/cli/src/auto-deploy-vm' -o auto-deploy-vm; chmod a+x auto-deploy-vm```   
**Note:** If above link is not accessible, Generate new one based on the branch, use that for deployment   

4. Use below command for help:   
   `sh auto-deploy-vm -h`   

**Note:** When deploying the software on RHEL 7.7, you must disable subscription manager. Run the following command on both nodes __prior__ to running `auto-deploy-vm` script:
```sh cortx-prereqs.sh --disable-sub-mgr -t <URL to Cortx release repository>```
   
## Where do I get information about VIPs and private IPs that I can use for VMs?

When provisioning VMs in LCO lab, you may use assigned IP addresses and/or hostnames.

The list is available in this spreadsheet: [CORTX-LCO-VM-StaticIP-List](https://seagatetechnology-my.sharepoint.com/:x:/g/personal/pradeep_gothoskar_seagate_com/EVcIzfOMhPZLl_0QAzCcAr0BTqDEMRmbh5lGwVjzrDHn5g?e=4%3AY1MuCV&at=9)

Each developer has 4 hostnames/IP addresses assigned to him/her. The developers may use the assigned IPs.

## Examples

For Dual Node:
```
# sh auto-deploy-vm -s <FQDN of server node VM> -p <password> \
-C cortx-s3-vip-vm-xxx.colo.seagate.com -M cortx-mgmt-vip-xxx.colo.seagate.com \
-i 192.168.252.125 -I 192.168.253.125 \
-t http://cortx-storage.colo.seagate.com/releases/cortx/github/cortx-1.0/rhel-7.7.1908/189/prod/   
```

For Single Node:
```
# sh auto-deploy-vm -S -C cortx-s3-vip-vm-xxx.colo.seagate.com \
-M cortx-mgmt-vip-xxx.colo.seagate.com -i 192.168.252.125 \
-t http://cortx-storage.colo.seagate.com/releases/cortx/github/cortx-1.0/rhel-7.7.1908/189/prod/   
```

**Repo Link:**   
Choose the latest build from the link below and use it for deployment.     
http://cortx-storage.colo.seagate.com/releases/cortx/github/cortx-1.0/rhel-7.7.1908/


## Optional Configuration and S3 sanity test :   
* salt 'srvnode-1' state.apply components.s3clients
* sh /opt/seagate/cortx/s3/scripts/s3-sanity-test.sh

## Default LDAP credentials:
* salt-call pillar.get openldap:iam_admin:secret --output=newline_values_only | xargs salt-call lyveutil.decrypt openldap

## Known Issues:   
[[Known-Issues-for-VM-Deployment]]

