[[_TOC_]]

# Install a vanilla OS for Centos 7.7.1908 release & log in to it                                                      
Install Centos 7.7.1908 and connect using root user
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
