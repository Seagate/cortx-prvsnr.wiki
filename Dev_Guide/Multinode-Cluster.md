# Setup Multi-node Cluster
To setup a node with required Salt-stack setup:
1. Pull ees-prvsnr repository on the node  
```
$ mkdir -p /opt/seagate
$ git clone http://gitlab.mero.colo.seagate.com/eos/provisioner/ees-prvsnr.git
$ cd /opt/seagate/ees-prvsnr
```  
2. Bootstrap the node  
```
$ sh /opt/seagate/ees-prvsnr/files/scripts/setup/bootstrap.sh
```  
3. Register minions  
```
# Check unregistered minions  
$ salt-key -L
$ salt-key -A -y
```  
4. Update Cluster.sls file  
```
# Using utils/configure-eos.py
$ cd /opt/seagate/ees-prvsnr
$ python3 utils/configure-eos.py -u cluster

# OR
# Modify cluster.sls pillar directly
$ vim /opt/seagate/ees-prvsnr/pillar/components/cluster.sls
```
5. Execute salt formulae
```
$ salt '*' state.highstate
```
