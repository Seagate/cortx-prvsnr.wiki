##### 1. Remove all the volume mappings from 5U84. 
  Optionally delete volumes to free up used space and Recreate volumes.


##### 2. Get the  BMCIP  of the system you would like to re-image from the `PUN Lab systems` google sheets. Link given below:  

   https://seagatetechnology.sharepoint.com/:x:/r/sites/EOS.Lab/_layouts/15/doc2.aspx?sourcedoc=%7BB02FDA22-7AC2-4A25-AF09-6D539C115303%7D&file=PUN%20Lab%20Systems.xlsx&action=default&mobileredirect=true&cid=202c8dd8-f3b9-4b3e-8d85-d5897aca4837  

##### 3. Login into the BMC of system in the browser using the BMCIP. `EX:` GIVEN BELOW.  

![MicrosoftTeams-image__1_](uploads/017240c10279f63d0991d05ec7ebc5f9/MicrosoftTeams-image__1_.png)  

##### 4. Goto Remote Control and select IKVM/HTML5 `EX: Given below.`  

![MicrosoftTeams-image](uploads/03b32e50ddc3f635b8b5f712a3d2dc32/MicrosoftTeams-image.png)  

##### 5. `Login` and `reboot` the system. While system is booting up, `Press F11` when you see white screen to get into the boot manager.  

##### 6. Select `IBA XE  slot 1800 v2432`  

![MicrosoftTeams-image__2_](uploads/ff8fa8e4322df9227a591fff520a637c/MicrosoftTeams-image__2_.png)  

##### 7. Select `Install RHEL 7.7-SuperMicro.`  

![MicrosoftTeams-image__3_](uploads/dc9c59f5c6bf5ccc78c53bd3438ffad7/MicrosoftTeams-image__3_.png)  

##### 8. After the systems is re-imaged and back up, change the hostname using the below command. Hostnames of the systems can be found from the 'PUN Lab Systems' google sheets page 'Net Name'  Column.  

   `$ hostnamectl set-hostname <hostname of the system>`  

     Eg: hostnamectl set-hostname `sm11-r20.pun.seagate.com`

##### 9. After setting the hostname, run 'service network restart' command. 


##### 10. Execute the following command to add RHEL "Entry-Level, Self-Support" subscription to the server.
    
    subscription-manager register --org='12926980' --activationkey='PUN-RHEL1'


Note: This is not HA license. For HA license, please contact Anudeep Kankipati.


##### 11. From 5U84, map all the volumes to both the nodes(4 hosts on 5U84). 


  
  



