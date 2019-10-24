**Follow below steps for manually upgrading the build on Hardware setups**

It involves -
*   Uninstall of existing build (teardown of all components)
*   Install new build ( Same process as we perform on OVA VM setups)

**Uninstall Existing build**

1. Stop mero cluster

   `hctl mero stop`

2. On both nodes in case of Dual node setup

    Mero cleanup

   `systemctl start mero-cleanup  `

    halon cleanup

   `systemctl start halon-cleanup`

3. stop all services one by one
   ```
   systemctl stop halond
   systemctl stop haproxy
   systemctl stop s3authserver
   systemctl stop slapd
   systemctl stop lnet  
   systemctl stop mero-kernel
   systemctl stop sspl-ll
   ```
4. teardown of all components :

   for single node setup
   ```
   salt 'eosnode-1' state.apply components.s3client.teardown
   salt 'eosnode-1' state.apply components.s3server.teardown
   salt 'eosnode-1' state.apply components.misc.build_ssl_cert_rpms.teardown
   salt 'eosnode-1' state.apply components.halon.teardown
   salt 'eosnode-1' state.apply components.eoscore.teardown
   salt 'eosnode-1' state.apply components.sspl.teardown
   salt 'eosnode-1' state.apply components.system.teardown

   ```
    For dual node setup 

   ```
   salt '*' state.apply components.s3client.teardown
   salt '*' state.apply components.s3server.teardown
   salt '*' state.apply components.misc.build_ssl_cert_rpms.teardown
   salt '*' state.apply components.halon.teardown
   salt '*' state.apply components.eoscore.teardown
   salt '*' state.apply components.sspl.teardown
   salt '*' state.apply components.system.teardown
   ```

5. Verify /var/mero partition. It should be empty, no files related to s3server (s3*) or mero (m0*)
   if they are lying there, remove all directories/files

6. copy existing cluster.sls to some temp location e.g : /tmp/cluster.sls

7. Remove /opt/segate/ees-prvsnr directory

**Install New Build**

1. Copy latest build at /opt/seagate/ location
  ```
  git clone ssh://git@gitlab.mero.colo.seagate.com:6022/eos/provisioner/ees-prvsnr.git
  git checkout -B ees1.0.0-PI.3-sprint9 tags/ees1.0.0-PI.3-sprint9
  ```

2. Update cluster.sls / copy from the temp location kept while uninstalling the stack

3. Update release tag in release.sls to latest build

4. Follow below steps for component installation

   For single node setup
   ```
   salt 'eosnode-1' state.apply components.system
   salt 'eosnode-1' state.apply components.sspl
   salt 'eosnode-1' state.apply components.eoscore
   salt 'eosnode-1' state.apply components.halon
   salt 'eosnode-1' state.apply components.misc.build_ssl_cert_rpms
   salt 'eosnode-1' state.apply components.s3server
   salt 'eosnode-1' state.apply components.post_setup
   ```

    For dual node :
    
    ```
    salt '*' state.apply components.system.storage
    salt '*' state.apply components.system
    salt '*' state.apply components.sspl  
    salt '*' state.apply components.eoscore
    salt '*' state.apply components.halon
    salt 'eosnode-1' state.apply components.misc.build_ssl_cert_rpms
    salt 'eosnode-2' state.apply components.misc.build_ssl_cert_rpms
    salt 'eosnode-*' state.apply components.s3server
    salt 'eosnode-1' state.apply components.post_setup
    ```

5. Check mero cluster status

   `hctl mero status`
