# Known Issues and Work Around for VM-Deployment

## Issues

1. **Subscription Manager issue**   
If found any issues while component deployment, check the log /var/log/seagate/provisioner/auto-deploy-cortx.log   
Try to found the failed component   
ex:   
[INFO    Aug  3 04:35 ]: Installing 'components.sspl'   
srvnode-1:   
  Name: sspl_uploads - Function: pkgrepo.managed - Result: Changed Started: - 04:36:01.788759 Duration: 31.866 ms   
  Name: sspl - Function: pkgrepo.managed - Result: Changed Started: - 04:36:01.820867 Duration: 30.468 ms   
----------   
          ID: Install cortx-sspl packages
    Function: pkg.installed
        Name: cortx-sspl
      Result: False
     Comment: Error occurred installing package(s). Additional info follows:

              errors:
                  - Running scope as unit run-7288.scope.
                    Loaded plugins: enabled_repos_upload, package_upload, product-id, search-
                                  : disabled-repos, subscription-manager
                    **This system is not registered with an entitlement server. You can use subscription-manager to register.**
                    Resolving Dependencies
                    --> Running transaction check
                    ---> Package cortx-sspl.noarch 0:1.0.0-510_gitb5f566f.el7 will be installed
                    --> Processing Dependency: cortx-libsspl_sec-method_none = 1.0.0-510_gitb5f566f.el7 for package: cortx-sspl-1.0.0-510_gitb5f566f.el7.noarch
                    --> Processing Dependency: cortx-libsspl_sec = 1.0.0-510_gitb5f566f.el7 for package: cortx-sspl-1.0.0-510_gitb5f566f.el7.noarch
                    --> Processing Dependency: udisks2 for package: cortx-sspl-1.0.0-510_gitb5f566f.el7.noarch
                    --> Processing Dependency: perl(Config::Any) for package: cortx-sspl-1.0.0-510_gitb5f566f.el7.noarch
                    --> Processing Dependency: hdparm for package: cortx-sspl-1.0.0-510_gitb5f566f.el7.noarch
                    --> Running transaction check   

if you see **"This system is not registered with an entitlement server"**, Then confirm that this is subscription-manager issue.   

**Work-Around**   
* Uninstall failed component using teardown   
  ex: salt "*" state.apply component.sspl.teardown
* Run cortx-prereqs.sh script again(on both nodes)   
* Run the below command   
  For single node   
  sh /opt/seagate/cortx/provsioner/cli/src/deploy-vm -S   
  For Dual node   
  sh /opt/seagate/cortx/provsioner/cli/src/deploy-vm -v   
