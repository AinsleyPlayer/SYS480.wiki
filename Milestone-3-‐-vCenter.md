# Requirements

The rough steps you will take, document and test include:
Download the vCenter to your datastore
Run the installer on xubuntu-wan
Create a datacenter called 480-yourname
Add your superX esxi system to your datacenter as a host

# General Steps

*Note: As of right now, the video references old vSphere/vCenter versions - we’re using 8.0! Also, the video mentions a spreadsheet of individual licenses for each student, that is no longer the case. Ignore licensing for now.


## Install vCenter
*This process takes 2 stages, each stage will prompt you for some configuration settings, and then grace you with a progress bar. Each stage will typically take 10-20 minutes to finish once you reach the progress bar - grab a coffee and be patient with it!



First do the following preparatory steps:

Ensure proper connection to & configuration of your domain

* On MGMT1, you will need to change your IPv4 settings use your domain controller as DNS server with a search domain of yourname.local

![image](https://github.com/user-attachments/assets/42a0fc2e-7546-45c0-9b79-dce0c4e793a3)




* Ensure connectivity and nslookup for your super, which you can do by adding an entry for it in /etc/hosts

1. Nslookup to vcenter.yourname.local will need to resolve in order for the vcsa install to work properly


![image](https://github.com/user-attachments/assets/838815bb-52b2-4d20-a0ed-b2d2e0582c32)


* Create DNS records for your vCenter & ESXi (if you haven’t done so already)
	

* Time server settings sync between host & DC are very important!

1. Ensure your ESXI host is synched to ntp.org

> Host->manage>time & date> NTP Server: pool.ntp.org

> Go to services, find NTP service, ensure it is started and set to start/stop with host



* On MGMT1 - Mount your VCSA ISO (you should have downloaded this to your ESXi datastore at the start of this lab!)

1. Make sure that your CDROM is connected

2. Once mounted you can navigate to /media/user/VMWare VCSA/vcsa-ui-installer/lin64

![image](https://github.com/user-attachments/assets/7df2e034-ca14-4513-b297-44e70a029f50)


We will now mount it (if it does not do that already).

![image](https://github.com/user-attachments/assets/81ce6e34-8144-4209-b072-4c6fae8befb6)

> Then you can run ./installer

![image](https://github.com/user-attachments/assets/6e1f9fc6-22dc-438c-bfa1-6535b51ecb47)



* Run through installer (this may take some time, 2 stages…)

![image](https://github.com/user-attachments/assets/c776ee55-5386-47d5-ad0a-5dabae55680c)

![image](https://github.com/user-attachments/assets/a4ac42f0-73d2-4784-8783-24e0dbdac45e)

![image](https://github.com/user-attachments/assets/c9c9c71c-2bbe-4e1c-a3f5-010519bc2fe8)





1. Thin Disk!!, select the new datastore you created (if you have it)

2. Be careful, don’t lose your VCSA root pass OR default SSO admin pass!!

> You can re-use the same pass for both

> Ryan can’t reset it for you





3. Create your default vcenter domain & admin

> administrator@vsphere.local is a good default

This lab will pause here and continue in a mini lab that will be tacked onto next week to give some breathing room, but we aren’t done with vCenter! We still need to integrate SSO and do some updates.


Take a quick demo video that shows the running VMs. Upload this video in your text submission or provide a link to your video hosted on google drive or github.
Include in your video a walk through of your techjournal