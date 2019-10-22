
### Introduction
This page describes setting up of the Gallium based storage controller.

### Installing Licenses
To use all the features of the storage controller like - creating virtual pools, copying volumes, snapshots, replication etc the appropriate license needs to be installed.
### Obtaining the license
The license need to be generated. For generating the license following things are required:
* Serial number of the expander
* The version of the Gallium controller - e.g. G265/G260 etc
* The features to be enabled

Once you have these information hande, go to the following portal (It's Seagate internal)
http://utils-stream.sw.lcd.colo.seagate.com/utility/

Follow the steps as shown in the screen shots below:

Login using your GID and password
![Screen_Shot_2019-10-22_at_7.41.30_PM](uploads/98a0f2a947452f2e15d4c52b58114156/Screen_Shot_2019-10-22_at_7.41.30_PM.png)

After logging in successfully, following options will be seen:
![Screen_Shot_2019-10-22_at_7.41.52_PM](uploads/55ffd888f5bb99d3a87f742339e264e3/Screen_Shot_2019-10-22_at_7.41.52_PM.png)

Select "Generate Certificates" option
![Screen_Shot_2019-10-22_at_7.42.06_PM](uploads/aee14cc6a3f0abaab6dab19db779103a/Screen_Shot_2019-10-22_at_7.42.06_PM.png)

Select the Codelevel (the version of the Gallium controller) e.g. G265
![Screen_Shot_2019-10-22_at_7.42.52_PM](uploads/4c31c696501bee08a60c5d6e2f2f2493/Screen_Shot_2019-10-22_at_7.42.52_PM.png)

Enter the last 6 digits of the Serial number of the expander, select OEM as Dothill and provide the arguments as:
"snapshots 512 volume-copy 1 vss 1 vds 1 rsr 1 split-mirror 1 virtualization 1"
This will enable the licenses for these features.

![Screen_Shot_2019-10-22_at_7.42.11_PM](uploads/a1a41c61cb8c977cf2f4273f090106b7/Screen_Shot_2019-10-22_at_7.42.11_PM.png)

Click on the "get certificate" option

![Screen_Shot_2019-10-22_at_7.42.56_PM](uploads/42f11b5b1ff4b381d1ebcd4ec23590d0/Screen_Shot_2019-10-22_at_7.42.56_PM.png)


This will create and download the certificate file, it's a text file with following content:

```
version: 4
snapshots: 512
volume-copy: 1
vss: 1
vds: 1
rsr: 1
split-mirror: 1
virtualization: 1
signature: 93b39134d1f92d0b05dd62d11c1105f9
```

This is your license file, keep it safe.

### Install the license using Web UI
To install the license select  
Login to the webUI
Go to "System" tab, click on the "Action" button and select "System Settings"
![Screen_Shot_2019-10-22_at_7.59.46_PM](uploads/da6500a93c4f221c2ca2057418c48b9f/Screen_Shot_2019-10-22_at_7.59.46_PM.png)

Go to "Install License" section
![Screen_Shot_2019-10-22_at_8.00.08_PM](uploads/9525fc60a9eb86a88ff11bd5178e7737/Screen_Shot_2019-10-22_at_8.00.08_PM.png)

Ensure you have clicked on the "Permanent License" option.
To select the license, click on "choose file" option and select the certificate file downloaded earlier
![Screen_Shot_2019-10-22_at_8.00.08_PM](uploads/000499f06d4bc1de576e79d31c2cc084/Screen_Shot_2019-10-22_at_8.00.08_PM.png)

Select the certificate file:
![Screen_Shot_2019-10-22_at_8.01.54_PM](uploads/3d66187ba239aceaeda3ac3d602c8bad/Screen_Shot_2019-10-22_at_8.01.54_PM.png)

Click on "apply"

![Screen_Shot_2019-10-22_at_8.02.05_PM](uploads/1cb8762f1a37e0a889d9c8266aa86600/Screen_Shot_2019-10-22_at_8.02.05_PM.png)

This will install the license.


### Setting up using Web UI

Please refer to the folowing guide:
https://docs.google.com/document/d/1opC6jlu07PWLTAMw6QBWslmH_QNTdjAehNGsRDAwIN8


### Setting up using CLI
