[[_TOC_]]

# Introduction
This page describes setting up of the Gallium based storage controller.

## Stages
Following stages summarize the setup of a Storage Enclosure
1.  Identify the IPs of the **Storage Controllers** on the required **Storage Enclosure**. These are required for remotely connecting to these controllers for further configuration. [IP's could be obtained only using a serial cable and LAB or site admin team has to be involved].
1.  Login to Web Browser Interface (WBI) using credentials provided and check for:  
    * [ ]  SAS port health on **Home** tab  
    * [ ]  On the **Systems** tab check all components are healthy and there are no reported errors or warnings  
1.  Installing licenses. Refer [Installing Licenses](#installing-licenses) section below.  
    NOTE: Typically an end user would never be required to execute this step.
1.  Create **Disk Groups**  
    1.  On the **Pools** tab, click **Action** and select **Add Disk Group**  
    1.  Ensure type **Virtual** and Data Protection **ADAPT**  
1.  Create **Volumes**  
    1.  On the **Volumes** tab, click **Action** and select **Create Virtual Volumes**  
1.  **Map Volumes** to the **Initiators**
    1.  On the **Mapping** tab, click **Action** and select **Map**  
    1. Map volume(s) to the initiator(s)  

For setup details refer to: [Setting up using Web UI](#setting-up-using-web-ui)

# Installing Licenses
To use all the features of the storage controller like - creating virtual pools, copying volumes, snapshots, replication etc the appropriate license needs to be installed.

## Obtaining the license prerequisites
For generating the license following things are required:
### Serial number of the expander
To obtain the serial number of the expander log in to the wbi of the controller.
Once logged in, go to the systems tab, select Rear tab and hover the mouse over the enclosure section, the details of the enclosure is displayed in the pop up box, look for the "Midplane Serial" in the enclosure details as highlighted in the black rectangle in the screenshot below.
![Screen_Shot_2019-11-06_at_7.02.00_PM](uploads/256cf3a7efa5e15b5023e6f0e004169a/Screen_Shot_2019-11-06_at_7.02.00_PM.png)
Note down the last 6 alphabets of the Midplace Serial number.
 
### Licensing Serial number & Licensing Version number
~~The version will be displayed at the top center of the wbi of the controller typically it starts with GN26*** or GT26*** etc. just use the first 4 letters like G265 in this case.~~
Go to **System Settings** => **Install License** tab and note the values circled in red:
![image](uploads/4e4c7936be8d3717227f3c638c4995e8/image.png)

### The features to be enabled
The feature list needs to be specified, for G265 version, enter following string sans double quotes:
"snapshots 512 volume-copy 1 vss 1 vds 1 rsr 1 split-mirror 1 virtualization 1"

## Obtaining the license file

Once you have these information, go to the following portal (It's Seagate internal)
http://utils-stream.sw.lcd.colo.seagate.com/utility/

Follow the steps as shown in the screen shots below:

Login using your GID and password
![Screen_Shot_2019-10-22_at_7.41.30_PM](uploads/98a0f2a947452f2e15d4c52b58114156/Screen_Shot_2019-10-22_at_7.41.30_PM.png)

After logging in successfully, following options will be seen:
![Screen_Shot_2019-10-22_at_7.41.52_PM](uploads/55ffd888f5bb99d3a87f742339e264e3/Screen_Shot_2019-10-22_at_7.41.52_PM.png)

Select "Generate Certificates" option
![Screen_Shot_2019-10-22_at_7.42.06_PM](uploads/aee14cc6a3f0abaab6dab19db779103a/Screen_Shot_2019-10-22_at_7.42.06_PM.png)

Select the Codelevel (the version of the Gallium controller) e.g. G265
![Screen_Shot_2019-10-22_at_7.42.11_PM](uploads/a1a41c61cb8c977cf2f4273f090106b7/Screen_Shot_2019-10-22_at_7.42.11_PM.png)


Enter the last 6 digits of the Serial number of the expander, select OEM as Dothill and provide the arguments as:
"snapshots 512 volume-copy 1 vss 1 vds 1 rsr 1 split-mirror 1 virtualization 1"
This will enable the licenses for these features.
![Screen_Shot_2019-10-22_at_7.42.52_PM](uploads/4c31c696501bee08a60c5d6e2f2f2493/Screen_Shot_2019-10-22_at_7.42.52_PM.png)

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


# Setting up using Web UI

Please refer to the folowing guide:
[Storage controller (Gallium) setup (WebUI)](https://seagatetechnology.sharepoint.com/:w:/r/sites/eos.devops/_layouts/15/Doc.aspx?sourcedoc=%7B11DEDBFA-52AA-429C-8730-5C73E177C8E0%7D&file=Storage%20controller%20(Gallium)%20setup%20(WebUI).docx&action=default&mobileredirect=true)
~~https://docs.google.com/document/d/1opC6jlu07PWLTAMw6QBWslmH_QNTdjAehNGsRDAwIN8~~

Video: https://drive.google.com/file/d/1IvglJ5o9ypYFIun2lXMEi29_XY7hIlqJ/view



# Setting up using CLI
