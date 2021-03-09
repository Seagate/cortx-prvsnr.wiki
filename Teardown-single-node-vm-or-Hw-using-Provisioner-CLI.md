# Teardown Node
Teardown allows user to remove components and cleanup what had been setup as part of provisioning.
This could be achieved either for entire system or for each component individually.

Since there are various inter dependencies of Cortx cluster services the same script to teardown cluster does not always work and the Cortx cluster needs different ways of teardown in different situation/scenarios.  

## Teardown Provisioner Deployed Environment
### Teardown All 
```
provisioner destroy
```

### Targeted Teardown
#### HA States
```
provisioner destroy --states ha
```
#### Control-path States
```
provisioner destroy --states controlpath
```
#### IO-path States
```
provisioner destroy --states iopath
```
#### 3rd Party Components
```
provisioner destroy --states prereq
```
#### Platform States
```
provisioner destroy --states system
```

## Teardown Provisioner Bootstrapped Environment 
1.  teardown bootstrapped environment  
    ```
    provisioner destroy --states bootstrap
    ```   
1.  Cleanup SSH  
    ```  
    rm -rf /root/.ssh
    ```  
