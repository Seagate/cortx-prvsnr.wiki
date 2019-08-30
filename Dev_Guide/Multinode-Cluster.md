# Setup Multi-node Cluster
To setup a node with required Salt-stack setup:
1. Pull ees-prvsnr repository on the node  
```
$ mkdir -p /opt/seagate
$ git clone http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr.git
$ cd /opt/seagate/ees-prvsnr
```  
2. Bootstrap the nodes (Both primary and others)  
```
$ sh /opt/seagate/ees-prvsnr/files/scripts/setup/bootstrap.sh
```  
3. Register minions (On primary only)  
```
# Check unregistered minions  
$ salt-key -L
$ salt-key -d ees-node1  # If present
$ salt-key -A -y
```  
4. Update Cluster.sls file (On primary only, but update entries for all nodes)  
```
# Using utils/configure-eos.py
$ cd /opt/seagate/ees-prvsnr
$ python3 utils/configure-eos.py -u cluster

# OR
# Modify cluster.sls pillar directly
$ vim /opt/seagate/ees-prvsnr/pillar/components/cluster.sls
```
5. Execute salt formulae (On primary only)  
```
$ salt '*' state.apply components.system
$ salt '*' state.apply components.sspl
$ salt '*' state.apply components.eoscore
$ salt '*' state.apply components.halon
$ salt 'eosnode-1' state.apply components.s3server
$ salt 'eosnode-2' state.apply components.s3server
$ salt '*' state.apply components.post_setup
```
