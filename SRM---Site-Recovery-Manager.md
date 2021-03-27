### VMware Hands-on-lab for VMware Site Recovery Manager

Visit the [HOL](https://labs.hol.vmware.com/HOL/catalogs/catalog/1212) link and search for: HOL-2105-01-SDC. Once you locate the lab click the enroll button. If you do not have a VMware Account, you will need to create one during the "Enroll" Process.

**Module 1 - VMware Site Recovery Manager Introduction**
* Main Console
<img width="1280" alt="Screen Shot 2021-03-27 at 2 07 48 PM" src="https://user-images.githubusercontent.com/56193455/112730703-5e081e00-8f09-11eb-95e9-d74d6951ba0c.png">

* Site Recovery Manager Summary page
<img width="1280" alt="Screen Shot 2021-03-27 at 2 34 59 PM" src="https://user-images.githubusercontent.com/56193455/112730746-a32c5000-8f09-11eb-8129-11d8e3082cf1.png">

* What version of vCenter is being used in Site A and Site B?
  * vCenter Version 7.0
* How many protection groups are configured in this instance of SRM?
  * Only 2 protection groups are configured

**Module 2 - Failing over a Virtual Machine with Site Recovery Manager**
* How many Recovery plans are there?
  * There are two recovery plans
* What is a protection group?
  * A collection of virtual machines that the Site Recovery Manager protects together.
* What is a recovery plan?
  * It controls every step of the recovery process, including the order in which the Site Recovery Manager powers on and off the virtual machines, the network addresses that the recovered virtual machines use, and so on. Recovery plans are flexible, customizable, and include one or more protection groups.
* Virtual Machines replicated from Site A. 
<img width="1280" alt="Screen Shot 2021-03-27 at 2 31 00 PM" src="https://user-images.githubusercontent.com/56193455/112730711-737d4800-8f09-11eb-9e7f-f079389b0ead.png">

* What is the replication status of the intro-app-01 VM?
  * The replication status is OK
* The recovery in progress 
<img width="1000" alt="Screen Shot 2021-03-27 at 2 39 45 PM" src="https://user-images.githubusercontent.com/56193455/112730873-64e36080-8f0a-11eb-9e7a-83e74ac7dc8a.png">

* The completed recovery
<img width="992" alt="Screen Shot 2021-03-27 at 2 41 06 PM" src="https://user-images.githubusercontent.com/56193455/112730900-8cd2c400-8f0a-11eb-93af-a8d42bb6512e.png">

* The Intro-App-01 VM running in Region B.
<img width="955" alt="Screen Shot 2021-03-27 at 2 46 15 PM" src="https://user-images.githubusercontent.com/56193455/112731045-5ea1b400-8f0b-11eb-84aa-91e027127095.png">

* The "Recovery Steps" tab in the "Introduction to Site Recovery" Recovery Plan
<img width="1023" alt="Screen Shot 2021-03-27 at 2 48 34 PM" src="https://user-images.githubusercontent.com/56193455/112731093-aa545d80-8f0b-11eb-8bef-04a2229d4526.png">

* The Reprotect in progress
<img width="1026" alt="Screen Shot 2021-03-27 at 2 52 02 PM" src="https://user-images.githubusercontent.com/56193455/112731186-26e73c00-8f0c-11eb-9ee0-0b92439362a8.png">

* The Recovery Complete status
<img width="1016" alt="Screen Shot 2021-03-27 at 2 59 01 PM" src="https://user-images.githubusercontent.com/56193455/112731357-197e8180-8f0d-11eb-89d1-b2ce8843752d.png">

* The Intro-App-01 VM running in Site A again
<img width="944" alt="Screen Shot 2021-03-27 at 3 00 53 PM" src="https://user-images.githubusercontent.com/56193455/112731404-682c1b80-8f0d-11eb-93fe-434e1d7e8474.png">

**Module 3 - Executing a Disaster Recovery Plan using Site Recovery Manager**
* New protection group
<img width="554" alt="Screen Shot 2021-03-27 at 3 10 27 PM" src="https://user-images.githubusercontent.com/56193455/112731593-ad048200-8f0e-11eb-83b8-4bf83f384f82.png">

* New recovery plan
<img width="993" alt="Screen Shot 2021-03-27 at 3 19 02 PM" src="https://user-images.githubusercontent.com/56193455/112732352-d07bfc80-8f0f-11eb-9320-7a8ced9149af.png">

* Completed Recovery Test
<img width="1023" alt="Screen Shot 2021-03-27 at 3 22 39 PM" src="https://user-images.githubusercontent.com/56193455/112732439-5dbf5100-8f10-11eb-8941-97cca602d584.png">

* Completed site-wide recovery
<img width="1021" alt="Screen Shot 2021-03-27 at 3 35 13 PM" src="https://user-images.githubusercontent.com/56193455/112732743-29e52b00-8f12-11eb-9d83-531e2f384738.png">

* All of the VMs running in the Region B data center
<img width="1200" alt="Screen Shot 2021-03-27 at 3 35 35 PM" src="https://user-images.githubusercontent.com/56193455/112732756-37021a00-8f12-11eb-80f7-a6efe9373b9d.png">

* The Audit report
<img width="1231" alt="Screen Shot 2021-03-27 at 3 39 56 PM" src="https://user-images.githubusercontent.com/56193455/112732832-bee82400-8f12-11eb-8cd0-21ca73b466dd.png">
