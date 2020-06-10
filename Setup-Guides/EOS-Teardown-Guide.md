[[_TOC_]]  

  Teardown allows user to remove components and cleanup what had been setup as part of provisioning.
  This could be achieved either for entire system or for each component individually.

  Since there are various inter dependencies of Cortx cluster services the same script to teardown cluster does not always work and the Cortx cluster needs different ways of teardown in different situation/scenarios.  
  Following section covers steps to run in such scenarios    

# Teardown cluster when the cluster is unstable and destroy-eos itself is hung :    
  Cluster can be unhealthy if:
    - one or more than one services or pcs resources are listed with status as Stopped/Offline   
    - cluster is in failed-over state.  
    - cluster is partially teared down  
    - cluster is teared down in wrong sequence  
   
  In such scenarios the destroy-eos may get stuck somewhere due to some unknown reason. 
  If the destroy-eos is stuck at some point for more that 30 minutes, check what service the salt-minion is running.   
    
  TO do so, keep the destroy-eos running on one session and open another ssh session for the same host (primary) and keep checking the running processes:   

  $ ` ps -e f`  
  This will list the processes in hierarchical manner (following is a snippet from the ps output):   

    ```
    206342 ?        Sl     0:00 /usr/bin/python3.6 -s /usr/bin/salt-minion
    206465 ?        S      0:00  \_ bash /opt/seagate/eos/hare/libexec/prov-ha-reset None
    206510 ?        S      0:00      \_ /usr/bin/python2 -Es /usr/sbin/pcs resource delete c2
    206516 ?        S      0:00          \_ /usr/sbin/crm_resource --wait
    ```

  Destroy-eos will run salt commands to teardown the components one after another. Like in above output the salt minion has invoked process 206510 to delete resource c2 ( pcs resource delete c2) which further has invoked process 206516 (crm_resource —wait).    
  To check if it’s proceeding or struck at  process 206516 keep running `ps -e f` command every 2-3 minutes, if it’s proceeding it will list the different  process under salt-minion. If it’s still shows the same command for more than 10-15 minutes it can be assumed   that the command is stuck for deleting resource C2.  
  In such scenario, to make destroy-eos proceed ahead kill the stuck process (the last pid in the hierarchy)   
   $ `kill -9 206516`  

  This should make destroy-eos proceed.  

  If it doesn’t, check the processes on second node and follow the same steps mentioned above.  
  Repeat the same process if the destroy-eos is stuck tearing down a next component.  

  Once destroy-eos completes successfully do reboot the nodes 


# Wipe out everything including provisioner packages:    
  **WARNING: This will wipe out everything including salt and provisioner packages**  
  * To wipe out everything at once, execute  
    $ `sh /opt/seagate/eos-prvsnr/cli/destroy-eos`    
    **NOTE:** There may be some failures, ignore them.  
  * Remove Provisioner, salt and cleanup /opt/seagate directory:  
    $ `sh /opt/seagate/eos-prvsnr/cli/destroy-eos --remove-prvsnr`   
      - Check & confirm if required rpms are removed (run **on both nodes**):  
        $ `rpm -qa | grep -E "eos|salt"`  
        If any rpms are still there, remove them manually **on both nodes**:  
          ```  
          $ for pkg in `rpm -qa | grep -E "eos|salt"`; do yum remove -y $pkg; done 
          $ rm -rf /etc/salt* && rm -rf /opt/seagate && rm -rf /root/.ssh/*   
          ```  

# Teardown only EOS components at once  
  **NOTE: This will remove all the EOS components (excluding Provisioner)**  
  Components that will be removed are:   
*   CSM  
*   SSPL  
*   HA(corosync pacemaker)  
*   Hare  
*   S3server  
*   Eos-core  
*   Lustre  
*   Rabbitmq  
*   Kibana  
*   Elasticsearch  
*   Statsd  
*   Openldap  
*   Un-configure other system components (cleanup storage partitions etc).  
    * Execute:  
      $ `sh /opt/seagate/eos-prvsnr/cli/destroy-eos`  

# Teardown only specific group components  
  destroy-eos now supports tearing down specific group states:  
  Provisioner has grouped up following components states:   
  1. iopath-states: lustre, eoscore, s3server, hare  
  2. ha-states: corosync-pacemaker, ees_ha  
  3. ctrlpath-states: sspl, csm   

  * To teardown only eos proprietary components i.e. eoscore, s3server, hare, sspl & csm, execute  
    $ `sh /opt/seagate/eos-prvsnr/cli/destroy-eos --ctrlpath-states --ha-states --iopath-states`  
  
  * Teardown specific group state  
    **NOTE: It is recommended to use it only if you understand the group-states inter-dependencies**  
    1. To teardown only ctrlpath states (sspl, csm) run:  
       $ `sh /opt/seagate/eos-prvsnr/cli/destroy-eos --ctrlpath-states`  
    1. To teardown only ha states (corosync-pacemaker, ees_ha) run:  
       $ `sh /opt/seagate/eos-prvsnr/cli/destroy-eos --ha-states`   
    1. To teardown only iopath states (lustre, eos-core, s3server, hare) run:  
       $ `sh /opt/seagate/eos-prvsnr/cli/destroy-eos --iopath-states`  
       **NOTE:** iopath states has dependency with ha-states, so use it cautiously, like following:  
       $ `sh /opt/seagate/eos-prvsnr/cli/destroy-eos --iopath-states --ha-states`  
    
   
#  Reinstall EOS proprietary components with different build   
   Following steps will re-install proprietary EOS components (eos-core, s3server, hare, sspl & csm).  
   This will keep the provisioner & third party components (haproxy, openldap etc) as is.  
   **NOTE: Due to interdependency of the EOS components, it's advised to do it only if you have the knowledge of component dependencies.  Also if the new build has provisioner changes that are required for some component then this is not recommended.**  

   - Teardown only eos proprietary components i.e. eoscore, s3server, hare, sspl & csm, execute  
      $ `sh /opt/seagate/eos-prvsnr/cli/destroy-eos --ctrlpath-states --ha-states --iopath-states`  
   
   - Cleanup the failed services   
      $ `systemctl reset-failed`  
   
   - Update new target_build  
      Update the target_build in release.sls. if you want to install eos compononts from some other build.  

     ```
     $ cat /opt/seagate/eos-prvsnr/pillar/components/release.sls | grep target_build
     target_build: http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1476/  
     ```  

   - Ensure all pre requisites services are up and running:  
     $`for service in firewalld slapd haproxy kibana elasticsearch statsd rabbitmq-server; do echo "$service"; salt '*' service.start $service; done`  
     **NOTE:** If any service is not started (reported False in above command), troubleshoot why it is failing to start, fix it and then move to the next step.  
    
   - Re-deploy EOS proprietary components with the target build updated in release.sls file in previous step  
     $`/opt/seagate/eos-prvsnr/cli/deploy-eos --iopath-states --ha-states --ctrlpath-states`    

   - Check if the cluster is started  
     $`pcs cluster status`  

   - Check if all the services in cluster are running  
     $`pcs status`  
     **The pcs status should show all the services started and cluster online**

   - Check if all required services are up and running:  
     $ `for service in firewalld slapd haproxy s3authserver lnet kibana elasticsearch statsd rabbitmq-server csm_web csm_agent sspl-ll pcsd ; do echo "$service"; salt '*' service.status $service; done`  

# Teardown the installed EOS components individually using salt commands(For Advanced users)

  **NOTE: Removing individual components one by one will break the EOS cluster run only if you know what you are doing**  

[Uninstall Existing build](../Dev_Guide/Build upgrade on Hardware nodes)

**Execute the following command(s) to tear down the eos components one by one:**  

  * Remove Management stack  
    $ `salt '*' state.apply components.csm.teardown`

    $ `salt '*' state.apply components.sspl.teardown`

  * Remove Data stack  
    $ `salt '*' state.apply components.ha.ees_ha.teardown`

    $ `salt '*' state.apply components.hare.teardown`

    $ `salt '*' state.apply components.s3server.teardown`

    $ `salt '*' state.apply components.eoscore.teardown`

  * Remove pre-reqs  
    $ `salt '*' state.apply components.ha.haproxy.teardown`

    $ `salt '*' state.apply components.ha.corosync-pacemaker.teardown`

    $ `salt '*' state.apply components.misc_pkgs.openldap.teardown`

    $ `salt '*' state.apply components.misc_pkgs.statsd.teardown`

    $ `salt '*' state.apply components.misc_pkgs.rabbitmq.teardown`

    $ `salt '*' state.apply components.misc_pkgs.nodejs.teardown`

    $ `salt '*' state.apply components.misc_pkgs.kibana.teardown`

    $ `salt '*' state.apply components.misc_pkgs.elasticsearch.teardown`

    $ `salt '*' state.apply components.misc_pkgs.build_ssl_cert_rpms.teardown`