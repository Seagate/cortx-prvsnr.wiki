## Enable and Disable Ports For S3 Services On Public Data Network
The following ports are used by S3Services, which need to be blocked from firewall any external client for LDR-R1 requirements:  
Port 80  - S3 IO  
Port 9080 - S3 IAM  
These are disabled by default by the Provisioner.

### Manually configuring S3 ports
#### Enable Ports:
However, if the user wishes to open these ports for their requirement, as a workaround, the below commands can be executed on run-time.
```
sudo salt '*' firewall-cmd --zone=public-data-zone --add-port=80/tcp
sudo salt '*' firewall-cmd --zone=public-data-zone --add-port=9080/tcp
```  

#### Disable Ports:
In order to disable the ports without rebooting, the following CLI commands can be executed:  
```
sudo salt '*' firewall-cmd --zone=public-data-zone --remove-port=80/tcp
sudo salt '*' firewall-cmd --zone=public-data-zone --remove-port=9080/tcp
```

**Note:**  
These commands are executed on command-line as run-time implementation and they are only **effective until server reboot**.  
