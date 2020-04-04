[[_TOC_]]  

  Teardown allows user to remove components and cleanup what had been setup as part of provisioning.
  This could be achieved either for entire system or for each component individually.

# Wipe out everything including provisioner packages:    
  **WARNING: This will wipe out everything including salt and provisioner packages**  
  * To wipe out everything at once, execute  
    $ `sh /opt/seagate/eos-prvsnr/cli/destroy-eos && sh /opt/seagate/eos-prvsnr/cli/destroy-eos --remove-prvsnr && yum remove -y eos-prvsnr-cli`  
    **NOTE:** There may be some failures, ignore them.  
    - Check & confirm if everything is wiped out:  
      $ `rpm -qa | grep -E "eos-core|s3server|eos-hare|sspl|csm|eos-prvsnr|salt"`  

# Teardown all components at once  
  **NOTE: This will remove all the EOS components including third party packages**

  * To teardown all components i.e. entire system at once, execute:  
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
    
# Reinstall EOS components selectively with new build
* Remove existing EOS components 
   
#  Reinstall EOS components with different build   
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