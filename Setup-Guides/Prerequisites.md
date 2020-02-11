[[_TOC_]]

# Hardware Checklist                                                      
1. **Operating System**:                                                                                      
Centos 7.5.1804 or Centos 7.7.1908                                                                                                                                                      
*Note*: Install a vanilla OS for Centos 7.7.1908 release and connect using root user                                      
                                
1. **Network**:                                                                                                
*Single node EOS setup*: None                                                                                           
*Dual node EOS setup*:                                                                                                                                                                If two network interfaces are available  e.g. eth0 and eth1 on node1 then they should be available on node2 as well.                                                                                                            

1. **Hardware Configuration and Storage**:                                                                                
Minimum 2GB space should be available under /opt/ directory or partition                                                          
Minimum 2 LUNs available from storage controller or 2 raw disks available locally to the system: one for        metadata and one for data                                                                                                      

1. **Miscellaneous**:                                                                                                           
Connectivity to ci-storage.mero.colo.seagate.com                                               
Connectivity to internet to be able to download third party software                                                                                                                                                                                                                                                                                                                                                                                         

   Following ports needs to be opened:                                                                                                
   80 haproxy                                                                                                   
   443 haproxy                                                                                                                      
   8100 CSM                                                                                                                                                                                                                               

# Pre-setup Checklist
1.  Disable SE Linux:  
    $ `vi /etc/selinux/config`  
    **Set SELINUX=disabled**  
    ```
    # This file controls the state of SELinux on the system.
    # SELINUX= can take one of these three values:
    #     enforcing - SELinux security policy is enforced.
    #     permissive - SELinux prints warnings instead of enforcing.
    #     disabled - No SELinux policy is loaded.
    SELINUX=disabled
    # SELINUXTYPE= can take one of three two values:
    #     targeted - Targeted processes are protected,
    #     minimum - Modification of targeted policy. Only selected processes are protected.
    #     mls - Multi Level Security protection.
    SELINUXTYPE=targeted
    ```  
    **Restart node**  
    $ `shutdown -r now`
