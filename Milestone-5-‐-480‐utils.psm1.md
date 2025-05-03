# Requirements for Milestone 5

* License vCenter and vsphere/esxi if you haven’t already

![image](https://github.com/user-attachments/assets/01ec6e01-88f2-4b2a-aabf-1180cf2def6f)

* Install vscode on xubuntu-wan as well as the powershell extension

* Build a module skeleton as described [here](https://drive.google.com/file/d/1kbNHpB3e33u4uKJHXUu23PisHxQAWj9y/view?usp=sharing)


![image](https://github.com/user-attachments/assets/26121a1d-dc16-4f77-9af2-7252ea2decca)

![image](https://github.com/user-attachments/assets/1a03c287-b04f-4487-9438-eb39cf3e5e25)

![image](https://github.com/user-attachments/assets/c3e3f991-3dc4-4413-951b-c166449a57d5)

![image](https://github.com/user-attachments/assets/59832035-fc61-431e-a0a7-27bdce168099)

![image](https://github.com/user-attachments/assets/c0b14100-d2a1-460d-8302-f9655cb86994)

* Implement or improve upon the functions demonstrated

![image](https://github.com/user-attachments/assets/634a1db9-24b6-45a6-a69c-d3dc5d2d6897)

* Using what you know about PowerCLI now add functions to your 480Utils.psm1 module that allow you to do the following:

* Create a linked or full clone

1. Note, a full clone should be made from the "Base Snapshot" (which implies you create a temporary linked clone).  This is ideal for "live systems" that have a base snapshot in them like Server 2019 or vyos.
2. A linked clone from the "Base" snapshot


* The script will be able to gather other parameters either interactively (Read-Host) or via your configuration file.

1. The esxi server on which this clone is to run

2. The datastore where the clone should be stored

3. It makes sense to ask the user the name of the new clone


* You should fail gracefully and let the user know if any parameters are in error.



# Deliverables

A proof video similar to [this](https://drive.google.com/file/d/1mGaN5aoO-dqDPvbd_bdeI_BjzShpi-8u/view?usp=sharing) one but running in your own environment.

1. Show me an error handling example

* provide a quick code review of functions you have authored, do this by browsing the source in github.

* provide a run through of any of the tech journal entries you made



# Useful Powershell and PowerCLI functions.
These functions will be very useful to you in the development of cloner.
Read-Host
Write-Host
Connect-VIServer
Get-Folder
Get-VM
Get-Snapshot
Get-Datastore
New-VM
Remove-VM (careful here!!)

References:
https://developer.broadcom.com/powercli/
https://powercli-core.readthedocs.io/


Proof Check Rubric
licensed for vCenter and vsphere
create a linked clone
show your code
