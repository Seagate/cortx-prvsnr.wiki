# Auto deploy on dual nodes  
Setup guide to deploy 2-node Cortx cluster on hardware using automated command.  

1.  Ensure all [prerequisite steps](Setup-Guides/QuickStart-Guide#prerequisites) are followed.  
1.  In order to run end to end auto deployment script successfully the systems need to be in **clean state**   
    * Ensure both the nodes are either:  
      - freshly imaged  
      OR  
      - Cleanly teared down using ./destroy-cortx scirpt with --remove-prvsnr option.  
        - Check teardown steps [Teardown-Guide](Setup-Guides/Teardown-Guide)  
