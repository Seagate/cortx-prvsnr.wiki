<section>
  <h1>Table Of Contents:</h1>
</section>



# Using SaltStack    
Provisioning has 3 possible modes of operation that were tried out before arriving on the final approach:

*  Masterless: Salt formulae would be executed on each minion independently in absence of Salt master (using salt-call --local). This had lower overhead and worked fine with single node configuration.  
With multi-node configuration, the setup still was workable, however, the source of Salt formulae (cortx-prvsnr repo) required replication on each node. Also, assigning role to each node independently becomes challenging.  

*  Master-Minion: Primary node is elected as Salt master and minions installed on primary and non-primary nodes are connected to the master. This configuration allows better source code management, centralized control and possibility to remotely trigger execution using delegation (salt-syndic).  

*  SSH: This is a fallback mechanism and although similar to master-minion setup, requires each node to be configured in roster file.  


# High Level    
The provisioner code is broken down into 3 essential parts:
*  State files (./srv)
*  Static configuration data (./pillar)
*  Command Line Interface (./cli)

## Repo Structure    
An overview of folder structure in cortx-prvsnr repo
### files
Generic files used by Vagrantfile for Vagrant provisioning.

### pillar <sup>[[*](https://docs.saltstack.com/en/latest/topics/pillar/index.html)]</sup>
This is the static data stored as global variables and 

### srv    
#### top.sls
This is the top level state file referred to by highstate when executing SaltStack state(s).

#### _grains <sup>[[*](https://docs.saltstack.com/en/latest/topics/grains/index.html#writing-grains)]
This directory consists of custom grains.
It has a module to fetch MAC address and IP address data over IPMI and present it as `bmc_network` grain item. 

#### _modules <sup>[[*](https://docs.saltstack.com/en/latest/ref/states/writing.html#using-custom-state-modules)]</sup>
This directory consists of custom modules.
The `stx_disks.py` is available as a sample module for reference. 

#### components    
These are the Salt state formulae. They are categorized into components and sub-components under `./src/components`.
Each Cortx component represents a folder. There are other components which are either common (covered under `./srv/components/misc` and `./srv/components/ha`) and system level configurations (covered under `./srv/components/system`)
Sub-components are sub-directories under `./srv/components/<component>`
As of writing the components directory looks like:  
├───srv  
│   ├───components  
│   │   ├───csm  
│   │   ├───motr  
│   │   ├───ha  
│   │   │   ├───corosync-pacemaker  
│   │   │   ├───haproxy   
│   │   │   ├───cortx-ha   
│   │   │   ├───iostack-ha  
│   │   │   ├───ctrlstack-ha   
│   │   ├───hare  
│   │   ├───misc_pkgs  
│   │   │   ├───consul
│   │   │   ├───elasticsearch  
│   │   │   ├───ipmi  
│   │   │   ├───kibana  
│   │   │   ├───rabbitmq
│   │   │   ├───rsyslogs  
│   │   │   ├───ssl_certs  
│   │   │   ├───statsd  
│   │   │   └───openldap  
│   │   ├───nfs  
│   │   ├───performance_testing  
│   │   │   └───cosbench  
│   │   ├───provisioner  
│   │   ├───s3client  
│   │   │   ├───awscli  
│   │   │   └───s3cmd  
│   │   ├───s3server  
│   │   ├───sspl  
│   │   └───system  
│   │       ├───logrotate  
│   │       ├───chrony  
│   │       ├───firewall  
│   │       ├───logrotate  
│   │       ├───network  
|   │       |   ├───data  
|   │       |   ├───ipsec  
|   |       |   └───mgmt  
│   │       └───storage  

Each component/sub-component directory should consist of:  
A sls (Salt state) file or directory with collection of state files each addressing execution steps in entirety (attempting to following single responsibility principle).

*  **init**: Represents highstate of the component module and defines the execution sequence of the state files.

*  **prepare**: This is a preparatory step that sets up the platform before initiating the setup. It shall consist of tasks such as
   * Package repo setup
   * Performs pre-setup validations for the component being setup
   * Ensuring any stray files/configs are cleaned, if essential
   * Updating cache for package repositories
   * Temporary supporting/dependency service stoppages, if need be

*  **install**: Installation of component and its requisite packages. It is expected that the component package to include all the required dependencies. However, in absence of component package's ability to have all requisites installed, provisioner would address such installation from this file/directory.

   Packages types to be installed include:
   *  RPM/DEB
   *  PIP
   *  Custom build requirements from source tar

*  **config**: Any configurations required for base (factory/field) setup of the component shall be covered in this file/directory. In ideal world, this would be a simple call to component provided ***init*** file. This state file should also allow for correcting any deviations caused by user over-rides.

   This would consist of:
   *  Copying configuration files to target directories
   *  Modifying the config to suit the target node environment
   *  Execute initialization and configuration scripts

*  **start**: Start component services
*  **stop**: Stop component services
*  **housekeeping**: Any expected clean-up activities for junk files created during setup and if required, during operation phase.  
*  **sanity_check**: This is a crucial stage as its outcome would determine and confirm the healthy state of the component in operation (post setup). This should be an independently reusable component.
*  **teardown.sls**: This is a special case that would be triggered only on demand and not as part of normal setup procedure. The purpose of this stage would be to undo all the changes made by all above stages (esp. Install and Config). Ideally after a teardown stage the system would be back to a state as before the start of respective component provisioning.  

**Note**: It is not always essential to populate/implement each state file mentioned above.

## Static Configuration Data    
Pillar is an interface for Salt designed to offer global values that can be distributed to minions. [Ref.](https://docs.saltstack.com/en/latest/topics/pillar/)

For Cortx and supported components the default pillar data is maintained under:
*  Repo path: `./pillar/components`
*  Installed path: `/opt/seagate/cortx/provisioner/pillar/components`

It's recommended that the Pillar data should be updated using `provisioner pillar_set` cli, although it's possible to update these files manually.

## Command Line Interface [CLI]    
These are set of helper scripts that support initial setup of Saltstack, configuration info, start/stop component services.  
More detailed information is available at: [CLI](CLI)

# Framework of Southbound API
Southbound API is an interface expected by Provisioner. This interface provides a mechanism for interaction across Provisioner and interacting components.
The basis of such interactions would be a setup.yaml file that is maintained by each participating component under `/opt/seagate/cortx/<component>/conf/setup.yaml`

This file has the following structure:
```
#
# Copyright (c) 2020 Seagate Technology LLC and/or its Affiliates
#
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU Affero General Public License as published
# by the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
# GNU Affero General Public License for more details.
# You should have received a copy of the GNU Affero General Public License
# along with this program. If not, see <https://www.gnu.org/licenses/>.
# For any questions about this software or licensing,
# please email opensource@seagate.com or cortx-questions@seagate.com.
#

<component>:
  post_install:
    script: null
    args: null
  config:
    script: null
    args: null
  init:
    script: null
    args: null
  test:
    script: null
    args: null
  reset:
    script: null
    args: null
  backup:
    files:
      - /var/lib/my_file1
      - /etc/component/my_config_file2
  sync:                               # No doc: avoid using this
    files:
      - /var/lib/my_file1
      - /etc/component/my_config_file2
  refresh_config:
    script: null
    args: null

support_bundle:
  - /opt/seagate/cortx/provisioner/cli/provisioner-bundler
```

## setup.yaml File Sections Explained
* **The root node (\<component\>)**: is the name of the component. This has to be same as the name mentioned in `/opt/seagate/cortx/<component>/conf/setup.yaml`.  
* **Sub-sections** for <**component**> root node:  
    * **post_install**:  This section is called after the component rpm is installed from config .sls  
        **script**:  Script to be executed provided by component pertaining to this section  
        **args**:  A list of arguments (in yaml format) for the script mentioned against **script**  
    * **config**: This section shall follow the post_install and is intended to allow components to update/adjust the configurations according to local environments  
        **script**:  Script to be executed provided by component pertaining to this section  
        **args**:  A list of arguments (in yaml format) for the script mentioned against **script**  
    * **init**: This section has a purpose to initialize the component (i.e. mark it ready) for service. This shall config the config stage  
        **script**:  Script to be executed provided by component pertaining to this section  
        **args**:  A list of arguments (in yaml format) for the script mentioned against **script**  
    * **test**: This section should have scripts to validate the state of the component, i.e. to ensure component sanity post deployment. This would be post the **init** stage  
        **script**:  Script to be executed provided by component pertaining to this section  
        **args**:  A list of arguments (in yaml format) for the script mentioned against **script**  
    * **reset**: A reset script is supposed to cleanup the component after itself for any critical/non-critical data before the component package (rpm) is uninstalled  
        **script**:  Script to be executed provided by component pertaining to this section  
        **args**:  A list of arguments (in yaml format) for the script mentioned against **script**  
    * **backup**: Backup section is slightly different as here we don't execute any scripts. However, Provisioner would use a mechanism define in custom execution module sync.py to backup files (and restore when required)  
        **files**: The list of files to be backed-up. The same list would be used as a reference for restore. If a file specified in this list is missed, it would be skipped with a warning in `/var/log/seagate/provisioner/salt-minion.log`.  
    * **refresh_config**: Refresh config section would be used by the component to correct any deviations in config file detected by the component, which would have a detrimental impact on the service provided by the component  
        **script**:  Script to be executed provided by component pertaining to this section  
        **args**:  A list of arguments (in yaml format) for the script mentioned against **script**  

**support_bundle**: This is a special section used by [cortx-manager](https://github.com/Seagate/cortx-manager) to locate the script provided by the component for generating component specific support_bundle  

**NOTE**: Any section left blank in `setup.yaml` would be neglected. `refresh_config` as of the time of writing is only called in `deploy_replacement` script on request by the components.  