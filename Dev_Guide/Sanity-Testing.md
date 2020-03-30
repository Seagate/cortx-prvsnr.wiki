[[_TOC_]]

# Sanity Testing

### CSM Sanity Testing  
$ `csm_test -f /opt/seagate/eos/csm/test/test_data/args.yaml -t /opt/seagate/eos/csm/test/plans/self_test.pln`  
##### Hit this in Browser:  
$ `https://smc35-m09.mero.colo.seagate.com:28100/#/login`  
`NOTE:` It depends on your node name. `[ smc35-m09.mero.colo.seagate.com ]`  

### SSPL Sanity Testing

$ `echo "state=active" > /var/eos/sspl/data/state.txt && PID=$(/sbin/pidof -s /usr/bin/sspl_ll_d) && sh /opt/seagate/eos/sspl/sspl_test/run_tests.sh`    
  

### S3 Sanity Testing  
 
$ `/opt/seagate/s3/scripts/s3-sanity-test.sh`


### Mero & Halon Sanity testing
TBD  
