Milestone 1 should be completed, we are going to augment our architecture further by deploying Windows Domain Controller, sysprepping & imaging, and then configuring AD services from powershell.

You can use my reference here for most of the content done in this lab ( https://github.com/AinsleyPlayer/SYS350-FA-2024/wiki/Milestone-2-%E2%80%90-AD,-vCenter,-and-SSO-Integration) 

# Requirements

In this lab you will create a sysprepped windows server 19 baseline.

## Installing Win Server 2019:

* Pull ISO to your datastore on ESXI

1. ISOs: X:\ISOs\S25\SYS480



* Create new VM - 4gb RAM, 90gb HDD, Network adapter on VMNet for now

1. SELECT THIN PROVISION!

2. 4gb sounds low, but we will be mostly just interfacing via SSH after install, you can always change later on if it gets laggy


![image](https://github.com/user-attachments/assets/f22714ae-dcea-411f-b69e-ec18c8a02419)


***


* Standard - Desktop Experience

1. You can do Core if you are confident though 🙂 (no, I will not :))

![image](https://github.com/user-attachments/assets/c62c20cb-8746-412d-9d19-c3d6afce6a4a)


***


* DON'T SET THE ADMIN PASSWORD

See how I didn't set a password, very demure, very mindful. 
![image](https://github.com/user-attachments/assets/e0f272b8-1ca5-48f4-9a84-d6f618eb7f25)

1. On that screen, use CTRL+SHIFT+F3 to enter audit mode

![image](https://github.com/user-attachments/assets/1c33ef08-e385-4bca-bfa4-f46fc64c2205)


2. Do NOT touch the small open dialogue (‘system preparation tool) for now

![image](https://github.com/user-attachments/assets/d2f0912c-98a4-4518-928b-46cd6a432c2e)


***


* Open Powershell, enter ‘sconfig’

1. Select 5: Change to manual windows updates

![image](https://github.com/user-attachments/assets/55483108-48e4-4923-a03e-a7660e94555a)

2. Select 9: Change timezone to Eastern

![image](https://github.com/user-attachments/assets/efb197f7-e867-4e97-befa-42d0d1ef0d53)

3. Select 6: Install updates - ALL (you will need an internet connection, or it will say ‘no applicable updates’)

![image](https://github.com/user-attachments/assets/25a4e3cd-c759-4cbb-ad92-a96e3b80e0e8)

This is going to take multiple reboots, continue rebooting, searching for more updates and installing until no more updates are found!
This may take up to an hour! Go get some coffee and clean up Tech Journals

Restart when prompted.



***

## Install VMware tools

* Right click in host console, guest OS - install vmware tools, this mounts to VM, then run in OS

![image](https://github.com/user-attachments/assets/5ab1ec8a-e2da-40f7-a285-40867b72c263)

1. Typical is fine

![image](https://github.com/user-attachments/assets/a2246d58-6662-4294-b4ec-b2b4d17c8cc1)
 
![image](https://github.com/user-attachments/assets/27fe9b7e-6370-4adf-b690-f948e4e0cf31)

And install. 

This will require a restart, so do that.

***

## Script

After you have installed all updates, VMWare tools, and restarted, then pull down the following Sysprep script: Sysprep script link: https://tinyurl.com/480sysprep 

* Use wget to download the file (or copy and paste into ISE)

* It’s highly recommended to run each line individually in order

(remember the password)
![image](https://github.com/user-attachments/assets/9ac38b0d-d574-4f55-aaa6-cc0b68551515)

1. Some lines are commented, uncomment them before running

* When you reach the following command, stop and reboot ‘C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml’

When run, you may encounter a pop-up saying ‘sysprep tool is already running’, reboot again and run that sysprep command again manually (close the sysprep popup mentioned earlier)

* Once you are booting into a normal windows login screen and can no longer enter audit mode, your sysprep has completed

* Finally, shut down and remove the CD/ISO from the VM in VM settings in ESXI

![image](https://github.com/user-attachments/assets/a6714646-8293-497f-932e-a94bdd9de4b8)

* Make sure you’re VM is powered off and take a snapshot, name it ‘Base’

![image](https://github.com/user-attachments/assets/89dd4ecf-0e6f-4c7e-9282-c600b7cfa0b9)


You’re done! You now have a clean snapshot of a Windows Server 19 we will use in future labs. You will also continue to use the VM now to set up your DC1, but having that clean snapshot is crucial, especially for future deployment/provisioning labs. Hold on to that clean snapshot, but moving forward we will continue with this VM as normal for setting up AD.



***

# AD Setup

For this part, there is no demo and I won’t outline the steps other than basic deliverables. You are expected to do the AD setup remotely from your Xubuntu management box via powershell commands and document all of them!

* Using your new baseline (make sure you have that Base snapshot), start it up and then access it only via SSH from your Xubuntu 

![image](https://github.com/user-attachments/assets/ac72057f-71e6-4a55-8c40-5f69b6115d2f)

* Add the Administrative user password

![image](https://github.com/user-attachments/assets/2ecbcb98-8f7d-46b2-90ec-ce0ffde14b84)

* Change the segment to 480-WAN give it an ip of 10.0.17.4/24 and a hostname of dc1, you will want DNS and Gateway 

pointing to vyos:10.0.17.2 initially

(run the command sconfig)

![image](https://github.com/user-attachments/assets/84b45e45-bd10-41ae-b54e-0312aab243e8)

![image](https://github.com/user-attachments/assets/d60f2840-1131-4f54-afae-64d630634022)

* Do remember to rename the computer before installing the forest if you didn't set it already.

![image](https://github.com/user-attachments/assets/1315adff-b1c1-42a1-bcfd-5362686c6323)

![image](https://github.com/user-attachments/assets/5592ce1c-fec1-4459-9fd9-702d1ba4d9df)

![image](https://github.com/user-attachments/assets/3c603a51-72d3-4fb8-ae82-7396acfe23e7)



***
# AD Cont (DNS & DHCP)

* Complete configuration using powershell/ssh from xubuntu-wan

1. Document all commands in your tech journal!

![image](https://github.com/user-attachments/assets/2f3b71d3-ffc3-4f9f-b403-fdd6658445ae)

* install adds (yourname.local)

![image](https://github.com/user-attachments/assets/a1458056-f6d8-4f98-b288-d960898320c1)


* install DNS

![image](https://github.com/user-attachments/assets/6a75d15b-1ee3-43a3-ae67-10e06e50d16d)


***

* create A and PTR entries for 
![image](https://github.com/user-attachments/assets/66fea955-75ab-43db-8277-8e67261b3999)
(enter info when prompted)

1. vcenter.yourname.local at 10.0.17.3
2. 480-fw as 10.0.17.2
3. xubuntu-wan at 10.0.17.100
4. dc1 (just PTR needs to be added) at 10.0.17.4

![image](https://github.com/user-attachments/assets/c76264eb-e72a-4c98-8ecb-843c052d6b77)


***

* enable remote desktop via powershell

![image](https://github.com/user-attachments/assets/e983e9fc-558e-4898-9fc4-81119fd977c7)

* install dhcp services

![image](https://github.com/user-attachments/assets/6af544b3-3713-4569-814a-2f0633680383)

![image](https://github.com/user-attachments/assets/5cd889b1-eed1-4098-9958-99bc7bc07952)

1. this is a good [reference](https://medium.com/@droidmlwr/install-ad-ds-dns-and-dhcp-using-powershell-on-windows-server-2016-ac331e5988a7)
2. create a dhcp scope from 10.0.17.101-150

![image](https://github.com/user-attachments/assets/ef7b1151-9115-4c66-92ee-64893ec694c4)

![image](https://github.com/user-attachments/assets/827464e7-491a-462d-893a-e2c807953e32)

![image](https://github.com/user-attachments/assets/18d268fc-c889-41b8-a206-ac7beffffc15)


3. router should be 10.0.17.2
4. dns server should be 10.0.17.4


![image](https://github.com/user-attachments/assets/491d9a0e-8ef7-4924-8c07-3c2d324e3e85)


![image](https://github.com/user-attachments/assets/903d3f24-71f7-4bc4-b7c8-e23ed374c05f)


![image](https://github.com/user-attachments/assets/edc87eed-73f3-429b-a82d-e76391a49aa6)

* make sure to create a named domain admin (yourname-adm.yourlastname.local)

![image](https://github.com/user-attachments/assets/0a559d01-daae-4073-a74d-22bea3a573f8)

![image](https://github.com/user-attachments/assets/2cbb09df-9746-4125-8840-4fafcd0911a7)

