# Validation Framework

# Proposed directory structure:  
At a high level the directory structure would consist of:  
*  **messages**: Directory for messages. It would consist of:  
    *  User messages: Translations for known standard cryptic messages from system (command output/logs)  
    *  log_messages: Messages that guide the user studying logs. This is essentially required if we plan to do localization in future.  
*  **scripts**: The validation scripts performing granular level checks of system processes/components. This directory structure would be discussed in detail in later parts of this document.  

A sample tree of directory structure for validation would be:  
```
├───validation  
│   ├───messages  
│   │   ├───user_messages (future_scope: localization)  
│   │   │   ├───error  
│   │   │   └───instructions  
│   │   ├───log_messages (future_scope: localization)  
│   ├───scripts  
│   │   ├───utils  
│   │   │   ├───network_connectivity_check  
│   │   │   ├───internal_storage_connectivity_check  
│   │   │   ├───external_storage_connectivity_check  
│   │   │   ├───raw_io_check_over_sas  
│   │   │   ├───raw_io_check_over_nw  
│   │   │   └───system_check  
|   │   │       ├───hw_check  
|   │   │       ├───hostname_check
|   │   │       ├───critical_dir_access_check  
|   │   │       ├───repo_source_check  
|   │   │       ├───gluster_replication_check  
|   │   │       ├───lvm_check  
|   │   │       └───salt_health_check  
│   │   ├───factory  
│   │   │   ├───pre_flight_check  
│   │   │   ├───bootstarp_readiness_check  
│   │   │   ├───deployment_readiness_check  
│   │   │   ├───boxing_readiness_check  
│   │   │   └───system_info  
│   │   └───field  
│   │       ├───hw_check  
│   │       ├───unboxing_readiness_check  
│   │       ├───unboxing_sanity  
│   │       ├───onboarding_readiness_check  
│   │       ├───onboarding_sanity  
│   │       ├───update_readiness_check  
│   │       └───replacement_checks  
|   │           ├───system_check  
|   │           ├───bootstrap_readiness_check  
|   │           ├───bootstrap_success  
|   │           ├───stage_1_readiness_check  
|   │           ├───stage_1_success  
|   │           ├───stage_2_readiness_check  
|   │           ├───stage_2_success  
|   │           └───post_replacement_check  
```


# Scripts
The scripts directory shall be logically segregated into:  
*  **utils**
*  **factory**  
*  **field**  

## Utils
Utils would be a common library of reusable modules that would be reused with specific validation scripts targeting a specific logical role.
Example of scripts under Utils would be:  
*  **logger**
*  **exit_trap**
*  **network_connectivity_check**: Tools to test network connectivity
    * **ping_test**
    * **port_check**
*  **internal_storage_connectivity_check**: Check storage sanity on server node  
*  **external_storage_connectivity_check**: Check storage sanity on storage enclosure  
*  **raw_io_check_over_sas**: FIO kind of utility to test IO on SAS channels  
*  **raw_io_check_over_nw**: iperf kind of utility over ib/tcp channels  
*  **system_check**: Various sanity checks for system components (SW/HW)  
    * hw_check  
    * hostname_check
    * critical_dir_access_check  
    * repo_source_check  
    * gluster_replication_check  
    * lvm_check  
    * salt_health_check  

## Factory  
The section consists of scripts performing validation in factory environment.  
Each logical validation scenario shall represent a script, which aggregates the validation modules from utils.  

## Field  
The scripts performing validation in field on customer environment.  
Each logical validation scenario shall represent a script, which aggregates the validation modules from utils.  

# Salt Modules
Our salt formula under srv directory follows a strict discipline of structure. Thus each component module has `prepare.sls` and `sanity_check.sls`  

In place validations for each components modules can and shall be performed using:  
*  **prepare.sls**: For check prior to starting installation and configuration of a component  
*  **sanity_check.sls**: For check post installation and configuration of a component  
