# Teardown the installed EOS components
Teardown allows user to remove components and cleanup what had been setup as part of provisioning.
This could be achieved either for entire system or for each component individually.

* [Uninstall Existing build](../Dev_Guide/Build upgrade on Hardware nodes)
# Stop all services
```
hctl shutdown
systemctl start mero-cleanup
systemctl stop haproxy
systemctl stop s3authserver
systemctl stop slapd
systemctl stop lnet  
systemctl stop mero-kernel
systemctl stop sspl-ll
```

# Teardown all components at once
To teardown all components i.e. entire system at once, execute  
$ `salt '*' state.apply components.teardown`

## Teardown the installed EOS components individually

**Execute the following command(s) to tear down the eos components one by one:**  
### Remove Management stack
$ `salt '*' state.apply components.csm.teardown`

$ `salt '*' state.apply components.sspl.teardown`
### Remove Data stack
$ `salt '*' state.apply components.hare.teardown`

$ `salt '*' state.apply components.s3server.teardown`

$ `salt '*' state.apply components.eoscore.teardown`

### Remove pre-reqs
$ `salt '*' state.apply components.ha.haproxy.teardown`

$ `salt '*' state.apply components.ha.corosync-pacemaker.teardown`

$ `salt '*' state.apply components.misc_pkgs.openldap.teardown`

$ `salt '*' state.apply components.misc_pkgs.statsd.teardown`

$ `salt '*' state.apply components.misc_pkgs.rabbitmq.teardown`

$ `salt '*' state.apply components.misc_pkgs.nodejs.teardown`

$ `salt '*' state.apply components.misc_pkgs.kibana.teardown`

$ `salt '*' state.apply components.misc_pkgs.elasticsearch.teardown`

$ `salt '*' state.apply components.misc_pkgs.build_ssl_cert_rpms.teardown`