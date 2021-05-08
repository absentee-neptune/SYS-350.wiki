**Creating the HA Network on ESXi**

Go to the ESXi host management UI. Log in as root and select _Networking_ from the navigator.

Click on _Add port group_ and type in the port group name (HA in this case). Next, select the vSwitch where you want the port group created or just create a new one. The promiscuous mode may be enabled on the vSwitch to allow inbound and outbound traffic to the rest of the world.

**Installing the Active Node**

Refer to the page [[vCenter]]

**Creating the HA Cluster**

First, go to the vCenter UI and log in as _administrator@vsphere.local_
* Using the vSphere Web Client, highlight the vCenter Server name in the navigator and select the _Configure_ tab. 
  * Under _Settings_, select _vCenter HA_ and click on the _Configure_ button.
* Select the newly created HA network and the Hosts wanting to be used for the Passive and Witness nodes.
* Type in the private HA IP addresses for both the Passive and Witness node.
* Review the configurations. Press Next.
* When ready, press Finish

***

[Presentation](https://docs.google.com/presentation/d/1JWvf4UweqQ6irgB-yjZgnhp7u-8f9k0i0NsqAoV1lUA/edit?usp=sharing)

I unfortunately still couldn't get the project to work so their is no formal demonstration for my environment.

### Resources
* https://www.altaro.com/vmware/how-to-deploy-a-vcenter-ha-cluster-part-1/
* https://masteringvmware.com/what-is-vcenter-ha/
* https://masteringvmware.com/how-to-configure-vcenter-ha-step-by-step/
* https://masteringvmware.com/how-to-do-vcenter-ha-failover-testing/
* https://docs.vmware.com/en/VMware-vSphere/6.7/com.vmware.vsphere.avail.doc/GUID-5F7DAFB2-60BD-4C50-A7E5-29A319CBB714.html
* https://www.itxperience.net/en/vsphere-6-agent-cant-send-heartbeats-host-is-down/