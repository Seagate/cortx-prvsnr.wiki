
# Deployment status

## Date: Sept 25 2020  
 * Build: [#84](http://cortx-storage.colo.seagate.com/releases/cortx/github/cortx-1.0/rhel-7.7.1908/84/prod)  
    Issues faced:  
     1. [EOS-13679](https://jts.seagate.com/browse/EOS-13679) ssh config file not found: /root/.ssh/config  
        Update: **Fixed**  
 * Build: [#96](http://cortx-storage.colo.seagate.com/releases/cortx/github/cortx-1.0/rhel-7.7.1908/96/prod/)  
    Issues faced:  
     1. [EOS-13687](https://jts.seagate.com/browse/EOS-13687) Logrotate component failure during deployment  
        Update: **Fixed**   
     1. cortx-ha failed at init stage.  
        Update: **Fixed in build #104**  

## Date: Sept 26 2020  
 * Build:  [#104](http://cortx-storage.colo.seagate.com/releases/cortx/github/cortx-1.0/rhel-7.7.1908/104/prod/)  
   **Deployed successfully on iu24/17-r21**  
   Issues faced:  
    1. SSPL Sanity failed.  

   Deployment failed on sm26/27-r19  
   Issues:  
    1. iostack-ha failed with "Non unique IP provided"  

