## Enable and Disable Ports in LDRv1 GA

The following ports are disabled in GA and blocked from external client. 

Port 80  - S3 IO 

Port 9080 - S3 IAM

**Enable Ports:**
However, if the user wishes to open these ports for their requirement, as a workaround, the below commands can be executed on run-time.

_**sudo salt '*' firewall-cmd --zone=public-data-zone --add-port=80/tcp**_

_**sudo salt '*' firewall-cmd --zone=public-data-zone --add-port=9080/tcp**_


### Note: 
These commands are executed on command-line as run-time implementation and they are only **effective until server reboot**.

**Disable ports:**
Inorder to disable the ports without rebooting, the following CLI commands can be executed:

_**sudo salt '*' firewall-cmd --zone=public-data-zone --remove-port=80/tcp**_

_**sudo salt '*' firewall-cmd --zone=public-data-zone --remove-port=9080/tcp**_