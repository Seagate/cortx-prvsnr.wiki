# Using auto-deploy to automatically provision single- or dual-node VM

## General Instructions

1. Provision a VM using either CloudForms for VM web GUI or CloudForms for VM API commands (refer to [this document](https://seagatetechnology-my.sharepoint.com/:w:/r/personal/trent_geerdes_seagate_com/_layouts/15/Doc.aspx?sourcedoc=%7B0f7bdaf9-bbcf-49c1-bbea-73db84f42e51%7D&action=view&wdAccPdf=0&wdparaid=5) for the available commands and options)

2. Download auto-deploy script from:

`http://ci-storage.mero.colo.seagate.com/releases/eos/uploads/prvsnr_uploads/auto-deploy-eos-vm.sh`

3. The script supports the following options:

```
[root@ssc-vm-0375 ~]# sh auto-deploy-eos-vm.sh -h
Usage:

For Dual Node:
auto-deploy-eos { -s <secondary node hostname (srvnode-2)> -p <password for sec node>
                  -t <target build url for EOS>
For Single Node:
auto-deploy-eos { -S -t <target build url for EOS> }
```

## Known caveats and limitations
1. The command must be run from the primary node in the cluster.
2. You must be root or use `sudo` to run the command.
3. Ensure the setup is clean and no eos rpms are installed.
4. Ensure that `/root/.ssh` directory is empty.

## Examples

For Dual Node:
```
# auto-deploy-eos -s ssc-vm-c-810.colo.seagate.com -p 'seagate' \
  -t http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/2023/
```

For Single Node:
```
# auto-deploy-eos -S -t http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/2023/
```