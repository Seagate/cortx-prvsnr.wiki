# Teardown the installed EOS components
Teardown allows user to remove components and cleanup what had been setup as part of provisioning.
This could be achieved either for entire system or for each component individually.

# Teardown all components at once
To teardown all components i.e. entire system at once, execute  
$ `salt '*' state.apply components.teardown`

## Teardown the installed EOS components individually

**Execute the following command(s) to tear down the eos components one by one:**  

$ `salt '*' state.apply components.halon.teardown`

$ `salt '*' state.apply components.haproxy.teardown`

$ `salt '*' state.apply components.openldap.teardown`

$ `salt '*' state.apply components.s3server.teardown`

$ `salt '*' state.apply components.eoscore.teardown`

$ `salt '*' state.apply components.sspl.teardown`

$ `salt '*' state.apply components.system.teardown`