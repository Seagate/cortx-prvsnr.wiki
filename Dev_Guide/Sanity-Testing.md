[[_TOC_]]

# Sanity Testing

### CSM Sanity Testing  
$ `csm_test -f /opt/seagate/cortx/csm/test/test_data/args.yaml -t /opt/seagate/cortx/csm/test/plans/self_test.pln`  
##### Check this url in Browser:  
`https://sm27-r22.pun.seagate.com:28100/#/login`  
**NOTE: Replace the sm27-r22.pun with your hostname in the url above**.   

### SSPL Sanity Testing
  
$ `echo "state=active" > /var/cortx/sspl/data/state.txt && PID=$(/sbin/pidof -s /usr/bin/sspl_ll_d) && kill -s SIGHUP $PID && sh /opt/seagate/cortx/sspl/sspl_test/run_tests.sh`    
  

### S3 Sanity Testing  
 
Update the s3client pillar with `Cluster IP`.

$ `salt 'srvnode-1' state.apply components.s3clients`  

$ `/opt/seagate/cortx/s3/scripts/s3-sanity-test.sh`


### Mero & Halon Sanity testing
TBD  
