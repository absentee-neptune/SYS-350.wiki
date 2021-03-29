**Create TEST01 VM**
* On the `ESXI1` host (`10.0.17.20`) in the cluster, create a new VM called `TEST01`
  * Set the OS family to `Linux` and the OS to `CentOS 7`
  * Set the Hard Disk to 2GB
  * This VM will not have the CD Drive connected, so no `.iso` file
  * This VM will be connected to `Management Network`
* Start the VM once ready

**Verify Nested Hosts Configuration**
* On each Nested-ESXi host, verify that there is a VMkernel adapter labeled `vMotion` with an IP of 10.0.17.3X and the vMotion service enabled
* On the Nested-ESXi cluster, make sure DRS is enabled and that it is set to Fully Automated

**Migrate**
* Right-click on `TEST01` on press `Migrate`
  * Select `Change both compute resource and storage` as the migration type
  * Select the `ESXI2` host (10.0.17.21) as the compute resource
  * Select a datastore to transfer the VM storage


**Observed Processes with Migration**
* 

***

### Milestone Completion
[Reflection]()