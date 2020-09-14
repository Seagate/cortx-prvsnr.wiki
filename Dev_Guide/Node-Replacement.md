# Replace Secondary Node
1.  Recover cluster on live node (**srvnode-1**) to enable a healthy fail-over, in case it has not already happened:  
    ```
    pcs resouce cleanup --all
    ```  
    **NOTE**: This might take time. It is advisable to wait upto 15 minutes.
1.  Connect a replacement node to the storage and the live node. Ensure the cabling is as per the designed specifications.
1.  Power-up the replacement node
1.  Install OS on the replacement node
1.  Assign a root password to the new node
1.  Execute script `cortx-prereqs.sh` on the replacement node to install the required drivers
    E.g. `curl https://raw.githubusercontent.com/Seagate/cortx-prvsnr/dev/cli/src/cortx-prereqs.sh?token=APVYY2OF7AGVE4OKNBKL4CS7J47QC -o cortx-prereqs.sh; chmod a+x cortx-prereqs.sh; ./cortx-prereqs.sh --disable-sub-mgr`  
1.  copy key to replacement node from healthy node:
    ```
    scp -F /dev/null -r /root/.ssh/* <target_node_fqdn>:/root/.ssh/
    ```
1.  On successful reboot after above step, bootstrap provisiner  
    ```
    provisioner replace_node --node-id srvnode-2 --console
    ```
1.  Test success of bootstrap from srvnode-1 (live node):  
    ```
    salt '*' test.ping
    ```
1.  Setup multipath on replacement node from srvnode-1 (live node) 
    ```
    salt srvnode-2 state.apply components.system.storage.multipath.prepare
    salt srvnode-2 state.apply components.system.storage.multipath.install
    salt srvnode-2 state.apply components.system.storage.multipath.config
    ```
1.  Reboot the replacement node (srvnode-2):
    ```
    salt srvnode-2 system.reboot
    ```
1.  On successful reboot of replacement node, test connectivity for Salt from healthy node (**srvnode-1**):
    ```
    salt '*' test.ping
    ```
1.  From healthy node (srvnode-1), deploy replacement for replacement node (srvnode-2):
    ```
    /opt/seagate/cortx/provisioner/cli/src/deploy-replacement -Ssrvnode-2
    ```
1.  Wait for process to complete
