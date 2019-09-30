[[_TOC_]]

# High Level
The provisioner code is broken down into 3 essential parts:
*  State files (./srv)
*  Static configuration data (./pillar)
*  Command Line Interface (./cli)

## State Files
These are the Salt state formulae. They are categorized into components and sub-components under `./src/components`.
Each EOS component represents a folder. There are other components which are either common (covered under `./srv/components/misc` and `./srv/components/ha`) and system level configurations (covered under `./srv/components/system`)
Sub-components are sub-directories under `./srv/components/<component>`
As of writing the components directory looks like:
├───srv  
│   ├───components  
│   │   ├───csm  
│   │   ├───eoscore  
│   │   ├───ha  
│   │   │   ├───corosync-pacemaker  
│   │   │   ├───haproxy  
│   │   │   └───keepalived  
│   │   ├───halon  
│   │   ├───misc  
│   │   │   ├───build_ssl_cert_rpms  
│   │   │   └───openldap  
│   │   ├───nfs  
│   │   ├───performance_testing  
│   │   │   └───cosbench  
│   │   ├───post_setup  
│   │   ├───s3client  
│   │   │   ├───awscli  
│   │   │   └───s3cmd  
│   │   ├───s3server  
│   │   ├───sspl  
│   │   └───system  
│   │       ├───logrotate  
│   │       ├───ntp  
│   │       └───storage  

