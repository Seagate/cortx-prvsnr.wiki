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
* Create S3 IAM Account  
 $ `s3iamcli CreateAccount -n cloud -e cloud@seagate.com`

*  Account Password     
$ `Enter Ldap User Id :   sgiamadmin`  
$ `Enter Ldap password :    ldapadmin`   

* Create User  
 $ `s3iamcli CreateUser -n cloud -e cloud@seagate.com`    

* Replace the old AccessKeyId & SecretKey with generated new AccessKeyId & SecretKey  
$ `vim ~/.s3cfg`  
	
* List all accounts information  
$ `s3iamcli ListAccounts`  

* Bucket creation  
$ `s3cmd -c /root/.s3cfg mb s3://seagate`  

* List existing buckets information  
$ `s3cmd -c /root/.s3cfg ls`  

* Upload an object  
$ `cat > hello.txt`  
_Hello World!_  

  $ `s3cmd -c /root/.s3cfg put hello.txt s3://seagate`  
_upload: 'hello.txt' -> 's3://seagate/hello.txt'  [1 of 1]
13 of 13   100% in    0s   116.78 B/s  done_  
 	
* Download an object  
$ `s3cmd -c /root/.s3cfg get s3://seagate/hello.txt`  
_download: 's3://seagate/hello.txt' -> './hello.txt'  [1 of 1]
13 of 13   100% in    0s   171.11 B/s  done_  
 
  $ `cat hello.txt`  
    _Hello World!_
	
* List Objects in the Buckets  
$ `s3cmd -c /root/.s3cfg ls s3://seagate/`  
 
* Delete file from bucket   
$ `s3cmd -c /root/.s3cfg del s3://seagate/hello.txt`  
	
* Remove bucket  
$ `s3cmd -c /root/.s3cfg rb s3://seagate`  

* Create account login profile  
  $ `s3iamcli createaccountloginprofile -n cloud --password abcdef --access_key 8BizyuGKRviN-1treUgmIg --secret_key SokgBq6sIQv9mF7Yxr7vIYVy8sbcs3PTESShvCAg`  

* Get account login profile  
  $ `s3iamcli getaccountloginprofile -n cloud --password abcdef --access_key 8BizyuGKRviN-1treUgmIg --secret_key SokgBq6sIQv9mF7Yxr7vIYVy8sbcs3PTESShvCAg` 

* Create user login profile   
  $ `s3iamcli createuserloginprofile -n cloud --password abcdef --access_key 8BizyuGKRviN-1treUgmIg --secret_key SokgBq6sIQv9mF7Yxr7vIYVy8sbcs3PTESShvCAg`  

* Get user login profile  
  $ `s3iamcli getuserloginprofile -n cloud --password abcdef --access_key 8BizyuGKRviN-1treUgmIg --secret_key SokgBq6sIQv9mF7Yxr7vIYVy8sbcs3PTESShvCAg`   
  
> Note: If you want to Reset `s3server` component use the command given below:  
	$ salt-call state.apply components.s3server.teardown  

### Mero & Halon Sanity testing
TBD  
