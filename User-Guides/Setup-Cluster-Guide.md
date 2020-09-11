## CORTX Deployment using provisioner API:

`setup_cluster` command will setup Salt and Provisioner on the nodes.
Salt configuration will have multi-master support to recover/replace a node, if failed. 

### Cortx software stack deployment steps:

1.  Run cortx-prereqs script on both nodes

    `curl https://raw.githubusercontent.com/Seagate/cortx-prvsnr/dev/cli/src/cortx-prereqs.sh?token=APVYY2MPH7JJKSOU6RSSYCK7INI6U -o cortx-prereqs.sh; chmod a+x cortx-prereqs.sh; ./cortx-prereqs.sh --disable-sub-mgr`

2.  Identify primary node and run below commands on primary node

    1.  Install latest provisioner api from the build location 
        ```
        $ yum install http://cortx-storage.colo.seagate.com/releases/cortx/github/release/rhel-7.7.1908/2795/prod/$(curl -s http://cortx-storage.colo.seagate.com/releases/cortx/github/release/rhel-7.7.1908/2795/prod/|grep python36-cortx-prvsnr| sed 's/<\/*[^>]*>//g'|cut -d' ' -f1)
        ```  
        Note : To install python36-cortx-prvsnr rpm from different build install, replace 2795 with the required build numbe

    2.  Verify provisioner version (0.26.0 and above)
        ```
        $ provisioner --version
        ```
    
    3.  Copy config.ini file to some location:   
        ```
        $ cp ~/projects/cortx-prvsnr/pillar/components/samples/generic_config.ini ~/config.ini
        ```
        Update required details in `~/config.ini`  

    4.  Run setup_cluster provisioner cli command
        ```
        provisioner setup_cluster --console-formatter full \  
          --logfile --logfile-filename ./setup.log \  
          --source local --local-repo ~/projects/cortx-prvsnr \  
          --srvnode1 user@fqdn1/hostname \
          --srvnode2 user@fqdn2/hostname \  
          --config-path ~/config.ini --ha  
        ```

        below are supported parameters of setup_cluster:
        ```
        --config-path STR     config.ini file path to update salt data (default:
                                None)
        --name STR            A name to assign to the setup profile, auto-generated
                                by default (default: None)
        --profile STR         the path to the setup profile directory, auto-
                                generated inside current directory by default, if
                                specified '--name' option is ignored (default: None)
        --source STR          the source for provisioner repo installation [choices:
                                local, gitrepo, rpm, iso] (default: rpm)
        --prvsnr-version STR  Provisioner version to setup (default: None)
        --local-repo PATH     the path to local provisioner repo (default: None)
        --iso-cortx PATH      the path to a CORTX ISO (default: None)
        --iso-cortx-deps PATH
                                the path to a CORTX dependencies ISO (default: None)
        --url-cortx STR       Cortx repo url (default: None)
        --url-cortx-deps STR  Cortx dependencies url (default: None)
        --target-build STR    Cortex integration release version repo URL/path E.g.
                                (default: http://cortx-storage.colo.seagate.com/releas
                                es/eos/github/release/rhel-7.7.1908/last_successful/)
        --update              update initial configuration (default: False)
        --rediscover          update host related configuration and connections
                                (default: False)
        --srvnode1 [USER@]HOSTNAME[:PORT]
                                srvnode-1 host specification (default: 127.0.0.1)
        --ha                  turn on high availbility setup (default: False)
        --glusterfs-docker    configure in-docker glusterfs servers (default: False)
        --srvnode2 [USER@]HOSTNAME[:PORT]
                                srvnode-2 host specification (default: srvnode-2)
        ```
    
        NOTE: 
        * Always use --config-path to avoid manual efforts required to update salt data
        * For each source type (local, iso, rpm) respective repo path should be provided. <br/>
            1. for rpm source, --url-cortx and --url-cortx-deps parameters are mandetory
            2. for iso source, --iso-cortx and --iso-cortx-deps parameters are mandetory
            3. for local source, --local-repo paramter is mandetory
        * gitrepo source is not yet supported

3.  Once setup_cluster command is executed successfully, verify salt master setup on both nodes (setup verification checklist)
        ```
        salt '*' test.ping  
        salt "*" service.stop puppet
        salt "*" service.disable puppet
        salt '*' pillar.get release  
        salt '*' grains.get node_id  
        salt '*' grains.get cluster_id  
        salt '*' grains.get roles  
        ```

4. Run deploy command to deploy cortx software stack:  
      `/opt/seagate/cortx/provisioner/cli/src/deploy -v`


## Known issues:  
1.  Known Issue 19: [Known Issue 19: LVM issue - auto-deploy fails during provisioning of storage component (EOS-12289)](https://github.com/Seagate/cortx-prvsnr/wiki/Deploy-Stack#manual-fix-in-case-the-node-has-been-reimaged)  
2.  Pillar data changes after node reboot
Reason: GlusterFS service doesn't automatically start after node reboot.
Solution: Restart Gluster services and re-mount shared volumes:
```
salt "*" service.start glusterd.service
salt "*" service.start glusterfsd.service
salt "*" service.start glusterfssharedstorage.service
salt "*" cmd.run "mount -a"
salt "*" saltutil.refresh_pillar
```

## Node Replacement  

**replace_node** command helps to recover/replace node from failed state 

## Prerequisites: 
1.  At least one node must be in healthy state (salt master should be running)

## Steps: Run Replace Node
Refer Wiki: [Node-Replacement](Node-Replacement)