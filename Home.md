[[_TOC_]]

# Introduction
The purpose of this repository is to provide a provisioning framework for EOS project.
The objective shall be to
*  Provision an environment (Dev, QA, Lab, Production) with minimal user intervention
*  To maintain modularity/granularity of stages in Provisioning, so as to help enhancements, maintainability and training with minimal collateral impacts
*  To act as single source of truth, reducing confusion of resource references (which is why the reliance would be on Readme.md and GitLab Wiki docs)

# Repo Structure
An overview of folder structure in eos-prvsnr repo
## files
Generic files used by Vagrantfile for Vagrant provisioning.

## pillar <sup>[[*](https://docs.saltstack.com/en/latest/topics/pillar/index.html)]</sup>
This is the static data stored as global variables and 

## srv
### top.sls
This is the top level state file referred to by highstate when executing SaltStack state(s).

### _grains <sup>[[*](https://docs.saltstack.com/en/latest/topics/grains/index.html#writing-grains)]
This directory consists of custom grains.
It has a module to fetch MAC address and IP address data over IPMI and present it as `bmc_network` grain item. 

### _modules <sup>[[*](https://docs.saltstack.com/en/latest/ref/states/writing.html#using-custom-state-modules)]</sup>
This directory consists of custom modules.
The `stx_disks.py` is available as a sample module for reference. 

### components
This directory is a container for all EOS software components.
Components implemented and tested:
* [x] SSPL
* [x] Mero
* [x] Halon
* [ ] S3 Server
* [ ] CSM/Dashboard/Management
* [ ] Peripheral support software
  * [ ] ha
    * [ ] corosync
  * [ ] loadbalancer
    * [ ] keepalived
    * [ ] haproxy
* [ ] Platform
  * [ ] Log rotation
  * [ ] Time setup

Under each of these components/sub-components, a general structure of state files is followed:
* init.sls: Represents highstate of the component module and defines the execution sequence of the state files.
* prepare.sls: This is a preparatory step that sets up the platform before initiating the setup. It shall consist of tasks such as
Package repo setup
Ensuring any stray files/configs are cleaned, if essential
Updating cache for package repositories
Temporary supporting/dependency service stoppages, if need be
* install.sls: In this step, the provisioner would address all package installation requirements. Packages to be installed include
RPM
PIP
Custom build requirements from source tar
* config.sls: This part would be responsible for handling all configuration related tasks. It would consist of:
Copying configuration files to target directories
Modifying the config to suit the target node environment
Execute initialization and configuration scripts
* housekeeping.sls: Clean-up any temporary directories/files generated during prepare/config state
* sanity_check.sls: Ensure system is in Green state for the component being set-up. This would be a reusable component
* teardown.sls: This is a special case that would be triggered only on demand and not as part of normal setup procedure. The purpose of this stage would be to undo all the changes made by all above stages (esp. Install and Config). Ideally after a teardown stage the system would be back to a state as before the start of respective component provisioning.

**Note**: It is not always essential to populate/implement each state file mentioned above.

# Environments
## Dev Setup
For environment specific details please refer to:
http://gitlab.mero.colo.seagate.com/eos/provisioner/eos-prvsnr/wikis/Dev-Setup

## Factory Setup

## Lab Setup

## QA Setup
