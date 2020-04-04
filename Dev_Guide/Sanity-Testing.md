[[_TOC_]]

# Sanity Testing

### CSM Sanity Testing  
$ `csm_test -f /opt/seagate/eos/csm/test/test_data/args.yaml -t /opt/seagate/eos/csm/test/plans/self_test.pln`  
##### Check this url in Browser:  
$ `https://smc35-m09.mero.colo.seagate.com:28100/#/login`  
**NOTE: Replace the smc35-m09 with your hostname in the url above**.   

### SSPL Sanity Testing

$ `pip3.6 install flask==1.1.1`  
$ `echo "state=active" > /var/eos/sspl/data/state.txt && PID=$(/sbin/pidof -s /usr/bin/sspl_ll_d) && kill -s SIGHUP $PID && sh /opt/seagate/eos/sspl/sspl_test/run_tests.sh`    
  

### S3 Sanity Testing  
 
Update the s3client pillar with `Cluster IP`.

$ `vi /opt/seagate/eos-prvsnr/pillar/components/s3clients.sls`   

$ `salt 'eosnode-1' state.apply components.s3clients`  

$ `/opt/seagate/s3/scripts/s3-sanity-test.sh`


### Mero & Halon Sanity testing
TBD  
