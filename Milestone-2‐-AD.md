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

1. Typical is fine


***

## Script

After you have installed all updates, VMWare tools, and restarted, then pull down the following Sysprep script: Sysprep script link: https://tinyurl.com/480sysprep 

* Use wget to download the file

* It’s highly recommended to run each line individually in order

1. Some lines are commented, uncomment them before running

* When you reach the following command, stop and reboot ‘C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml’





