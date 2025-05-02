Here is another reference that is more severe in documentation:
https://github.com/AinsleyPlayer/SYS350-FA-2024/wiki/Milestone-2-%E2%80%90-AD,-vCenter,-and-SSO-Integration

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

(See Milestone 2)

* Time server settings sync between host & DC are very important!


1. Ensure your ESXI host is synched to ntp.org

> Host->manage>time & date> NTP Server: pool.ntp.org

> Go to services, find NTP service, ensure it is started and set to start/stop with host

![image](https://github.com/user-attachments/assets/e49802d7-dcd3-4963-bf4c-08c504b80fd8)

![image](https://github.com/user-attachments/assets/b28fbbae-405b-4384-ab32-f61d096f21e8)

![image](https://github.com/user-attachments/assets/ee3cc7f9-2dff-4bc6-b195-8b9321387487)

* On MGMT1 - Mount your VCSA ISO (you should have downloaded this to your ESXi datastore at the start of this lab!)

1. Make sure that your CDROM is connected

![image](https://github.com/user-attachments/assets/86d8dfee-9224-49c0-b1dd-d4d4a0a0c727)


2. Once mounted you can navigate to /media/user/VMWare VCSA/vcsa-ui-installer/lin64

![image](https://github.com/user-attachments/assets/7df2e034-ca14-4513-b297-44e70a029f50)


We will now mount it (if it does not do that already).

![image](https://github.com/user-attachments/assets/81ce6e34-8144-4209-b072-4c6fae8befb6)

> Then you can run ./installer

![image](https://github.com/user-attachments/assets/6e1f9fc6-22dc-438c-bfa1-6535b51ecb47)



* Run through the installer (this may take some time, 2 stages…)
1. Thin Disk!!, select the new datastore you created (if you have it)

2. Be careful, don’t lose your VCSA root pass OR default SSO admin pass!!

> You can re-use the same pass for both

> Ryan can’t reset it for you



![image](https://github.com/user-attachments/assets/c776ee55-5386-47d5-ad0a-5dabae55680c)

![image](https://github.com/user-attachments/assets/a4ac42f0-73d2-4784-8783-24e0dbdac45e)

![image](https://github.com/user-attachments/assets/c9c9c71c-2bbe-4e1c-a3f5-010519bc2fe8)

![image](https://github.com/user-attachments/assets/dfeab7b3-6c1d-4ed4-a7cf-e3fc915947fa)

![image](https://github.com/user-attachments/assets/2f826c99-ef1e-4606-baa5-a7a82d540f08)

![image](https://github.com/user-attachments/assets/fa676019-50b1-4901-9c3a-b47186fdbcfa)

![image](https://github.com/user-attachments/assets/0db1550d-432f-4ad9-b85d-408e0988f54b)

![image](https://github.com/user-attachments/assets/0c854811-b305-44be-8f10-25f408e396b4)

![image](https://github.com/user-attachments/assets/48787e01-24f2-437c-ac09-3f8f393228bd)

![image](https://github.com/user-attachments/assets/2fd373b1-03f7-4cff-b846-46032481b5b4)


3. Create your default vcenter domain & admin

> administrator@vsphere.local is a good default


![image](https://github.com/user-attachments/assets/a2c1b2f2-3446-4660-ac9f-0e29a16eb2c1)



***

Troubleshooting: I was getting a "Failed to get an ssl thumbprint of the target server certificate / Could not get certificate fingerprint from host" error when trying to get past vCenter Server deployment target. To fix this I made an Outbound and Inbound Firewall rule that allowed port 443 through, which fixed my issue. 

![image](https://github.com/user-attachments/assets/2cd08e1e-bda3-45ee-b65f-7fd35020fbef)


![image](https://github.com/user-attachments/assets/88f6721a-5e3c-450d-bd6d-c7dd3249cf6a)


***

![image](https://github.com/user-attachments/assets/a92c22c0-e550-4948-b6b7-35498095b52c)



***

## vSphere

We will start off by adding a new Datacenter for our vSphere Client.

![image](https://github.com/user-attachments/assets/0b11b880-e20f-4967-9252-763875875ef4)

![image](https://github.com/user-attachments/assets/8f126c34-8f0e-4763-b833-10294fcc9a0a)


Next we will add a host to our datacenter.

![image](https://github.com/user-attachments/assets/9288bc31-46f0-47e9-8f19-964208d7032e)

![image](https://github.com/user-attachments/assets/b1d2387b-1754-40ad-9f15-1c72af3f8c35)

![image](https://github.com/user-attachments/assets/f9205233-aa7d-48fd-82cd-8cb1c937c809)

![image](https://github.com/user-attachments/assets/10190290-f04d-44f1-aad3-ca1624ec02c3)

![image](https://github.com/user-attachments/assets/8bb2b5c9-23f2-427d-9636-a90856e9746c)

![image](https://github.com/user-attachments/assets/504f69a6-ddcc-470c-9d8d-922c0188b33f)

![image](https://github.com/user-attachments/assets/8431c2f0-34e1-43c4-a824-5494b220017d)

![image](https://github.com/user-attachments/assets/47950bfa-b264-4d2b-8c02-1569eef63496)


This lab will pause here and continue in a mini lab that will be tacked onto next week to give some breathing room, but we aren’t done with vCenter! We still need to integrate SSO and do some updates.



