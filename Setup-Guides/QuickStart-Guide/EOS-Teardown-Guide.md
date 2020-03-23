[[_TOC_]]  

  Teardown the installed EOS components & reinstall with new build.  
  Teardown allows user to remove components and cleanup what had been setup as part of provisioning.
  This could be achieved either for entire system or for each component individually.

# Reinstall EOS components selectively with new build
* Remove existing EOS components 
   - Stop the pcs cluster  
    $ `pcs cluster stop --force`  
   - teardown ha & IO components  
    $ `salt '*' state.apply components.csm.teardown; salt '*' state.apply components.sspl.teardown; salt '*' state.apply components.ha.ees_ha.teardown; salt '*' state.apply components.ha.corosync-pacemaker.teardown; salt '*' state.apply components.hare.teardown; salt '*' state.apply components.s3server.teardown; salt '*' state.apply components.eoscore.teardown`

   - Ensure that all eos packages are removed:  
    $ `rpm -qa | grep -E "mero|s3server|eos-hare|sspl|csm"`  
   - Remove checkpoint flag files   
    - for node-1  
    $ `rm -rf /opt/seagate/eos-prvsnr/generated_configs/eosnode*`  
    - for node-2  
    $ `ssh eosnode-2 "rm -rf /opt/seagate/eos-prvsnr/generated_configs/eosnode-2*.*"`  
    - Remove roaming ips/cluster ip assigned by HA  
      ```
      $ ip -o -h -4 addr | grep enp
       3: enp175s0f0    inet 172.19.20.10/16 brd 172.19.255.255 scope global enp175s0f0\       valid_lft forever preferred_lft forever
       3: enp175s0f0    inet 172.19.220.10/16 brd 172.19.255.255 scope global secondary enp175s0f0\       valid_lft forever preferred_lft forever
       5: enp175s0f1    inet 192.168.0.1/24 brd 192.168.0.255 scope global enp175s0f1\       valid_lft forever preferred_lft forever  
      ```
      This system had cluster ip assigned to enp175s0f0 interface, it needs to be deleted. Had there been a roaming ip assigned to it as well, it should be deleted as well.  
      $ `ip a del 172.19.220.10/16 dev enp175s0f0`      
      Ensure the ip address got removed  
      ```
      $ ip -o -h -4 addr | grep enp
       3: enp175s0f0    inet 172.19.20.10/16 brd 172.19.255.255 scope global enp175s0f0\       valid_lft forever preferred_lft forever
       5: enp175s0f1    inet 192.168.0.1/24 brd 192.168.0.255 scope global enp175s0f1\       valid_lft forever preferred_lft forever  
      **NOTE: Ensure this on both the nodes**  
      ```
   - Reboot both the nodes  
    $`salt '*' cmd.run "shutdown -r now"`  

-  Reinstall EOS components with new build
   * Update new target_build (if needed)  
     ```
     $ cat /opt/seagate/eos-prvsnr/pillar/components/release.sls | grep target_build
     target_build: http://ci-storage.mero.colo.seagate.com/releases/eos/integration/centos-7.7.1908/1169/  
     ```
     update the target_build in above file, if you want to install eos compononts from some other build.  
   * Create checkpoint files to ensure that deploy-eos skips installing the third party components  
     $ `salt 'eosnode-1' cmd.run "touch /opt/seagate/eos-prvsnr/generated_configs/eosnode-1.lustre"; salt 'eosnode-2' cmd.run "touch /opt/seagate/eos-prvsnr/generated_configs/eosnode-2.lustre"`  
   * Install corosync-pacemaker components  
     $ `salt '*' saltutil.refresh_pillar && salt '*' saltutil.sync_all && salt '*' state.apply components.ha.corosync-pacemaker`  
   * Clean yum cache data  
     $ `yum clean packages; yum clean headers; yum clean metadata; yum clean all; rm -rf /var/cache/yum`  
   * Run deploy-eos to install the eos components with target_build mentioned in release.sls  
     $ `sh /opt/seagate/eos-prvsnr/cli/deploy-eos -v`  
     **Note:If deploy-eos fails for package installation, run manual salt commands to install component by component**  
   * Check if the cluster is started  
     $`pcs cluster status`  
   * Check if all the services in cluster are running  
     $`pcs status`  

**The pcs status should show all the services started and cluster online**


# Teardown all components at once  
  **NOTE: This will remove all the EOS components including third party packages**

  * To teardown all components i.e. entire system at once, execute  
    $ `salt '*' state.apply components.teardown`

# Teardown the installed EOS components individually (For Advanced users)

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