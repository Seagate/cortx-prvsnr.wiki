# Validation Framework

Proposed directory structure:  
├───validation  
│   ├───messages  
│   │   ├───user_messages (future_scope: localization)  
│   │   │   ├───error  
│   │   │   └───instructions  
│   │   ├───log_messages (future_scope: localization)  
│   │   ├───scripts  
│   │   │   ├───common_utils  
│   │   │   │   ├───network_connectivity_check  
│   │   │   │   ├───internal_storage_connectivity_check  
│   │   │   │   ├───external_storage_connectivity_check  
│   │   │   │   ├───raw_io_check  
│   │   │   │   ├───raw_io_check  
│   │   │   │   └───system_check  
|   │   │   │       ├───hw_check  
|   │   │   │       ├───hostname_check
|   │   │   │       ├───critical_dir_access_check  
|   │   │   │       ├───repo_source_check  
|   │   │   │       ├───gluster_replication_check  
|   │   │   │       ├───lvm_check  
|   │   │   │       └───salt_health_check  
│   │   │   ├───factory  
│   │   │   │   ├───pre_flight_check  
│   │   │   │   ├───bootstarp_readiness_check  
│   │   │   │   ├───deployment_readiness_check  
│   │   │   │   ├───boxing_readiness_check  
│   │   │   │   └───system_info  
│   │   │   └───field  
│   │   │       ├───hw_check  
│   │   │       ├───unboxing_readiness_check  
│   │   │       ├───unboxing_sanity  
│   │   │       ├───onboarding_readiness_check  
│   │   │       ├───onboarding_sanity  
│   │   │       ├───update_readiness_check  
│   │   │       └───replacement_checks  
|   │   │           ├───system_check  
|   │   │           ├───bootstrap_readiness_check  
|   │   │           ├───bootstrap_success  
|   │   │           ├───stage_1_readiness_check  
|   │   │           ├───stage_1_success  
|   │   │           ├───stage_2_readiness_check  
|   │   │           ├───stage_2_success  
|   │   │           └───post_replacement_check  

