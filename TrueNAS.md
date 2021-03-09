**Enabling Settings on `Nested-LAN`**
* On the ESXi server, navigate to the Nested-LAN network
* Edit the settings and go to the Security Section
  * Press `Accept` on the Promiscuous Mode, Forged Transmits, and Mac Address Changes
* Press Save

**Deploying and Configuring TrueNAS VM**
* In the Center UI, select the _Virtual Machine_ tab on the side
* Select _Create/Register VM_
  * Leave the default selection then press Next
  * Select a name and guest OS
    * Name the new VM `TrueNAS`
    * Switch the Compatability to ESXi 6.5
    * Select Other for the Guest OS family
    * Select Other for the Guest OS version
    * Press Next
  * Select `datastore2-super5` as the Storage, then press Next
  * Customize the Settings to match this:    
    <img width="733" alt="Screen Shot 2021-03-08 at 6 28 59 PM" src="https://user-images.githubusercontent.com/56193455/110395582-640e8b80-803c-11eb-865f-0dee66a09f03.png">
    > Make sure to change the Disk Provisioning for the Hard Disks to Thin Provisioning   
    and Select TrueNAS for the Datastore [ISO](https://www.truenas.com/download-truenas-core/) file
  * Review the configurations then press Finish
* Turn on and configure the "behind the scenes" configurations for the VM
  * Select `Install/Update`    
![](https://www.truenas.com/docs/hub/initial-setup/install/FirstTimeInstall/InstallerConsoleSetup_hu544c91beb0093b62663f7c1f09731c32_4712_1920x1080_fit_catmullrom_2.png)
  * Select the first Hard Drive for the installation, then confirm that you want to proceed
  * Then select `Fresh Install`
  * Then enter a root password to use for logging into the web UI
  * It will also ask at some point how you would like to boot it, select `BIOS`
* After rebooting the VM a couple of times, it will take you to a menu with 11 options

<img width="724" alt="Screen Shot 2021-03-08 at 6 40 23 PM" src="https://user-images.githubusercontent.com/56193455/110396313-d5027300-803d-11eb-82b2-9cfdc9a7ed59.png">

  * Select `Configure Network Interfaces` and change the IP address to the appropriate one
* After another reboot, in a browser navigate to the IP Address to access the Web UI
* This [resource](https://www.servethehome.com/building-a-lab-part-3-configuring-vmware-esxi-and-truenas-core/) can be used for the remainder of the lab to set up ISCSI and NFS shares within TrueNAS and connect them to our ESXi Server

***

### Milestone Completion

[Milestone Demonstration](https://drive.google.com/file/d/1BfINtlpoIbhBhAzuzY91KNqbONo10Y6G/view)

[Reflection](https://github.com/absentee-neptune/SYS-350/wiki/Week-6)