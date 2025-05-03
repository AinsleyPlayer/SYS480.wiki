# Updating vCenter


* Sign into your vCenter management interface with root

1. Hint: vCenter management interface is on port 5480

![image](https://github.com/user-attachments/assets/b0cd9864-055c-4be7-8505-2e391746726a)


* Head to update, stage & update

![image](https://github.com/user-attachments/assets/2603e807-b276-41a9-8f02-10c1fe1cb77b)


* *Note: The video for this section says “no later than 7.x..”, I am testing with version 8.X, feel free to use that as well - just be sure that your vCenter version is newer or of the same version as ESXi.

* This update may take another ~10 - 20 mins

* After updating, you may see “no healthy upstream” for up to a few minutes when attempting to reconnect to the main vSphere client - your client 


***

In vCenter, create a DataCenter called SYS480

* You only have one ESXi host, but this is where clusters of host(s) live.


Add superX as a host to your new datacenter (you should be able to do so by hostname)
(See Milestone 3)

License vCenter and superX:
> vSphere 
> 6N0AJ-NE00P-K8DN9-0J820-90A2H
> vCenter
> 1N42J-ZCHDN-681NE-09CKP-A422H
> Make sure to not only add, but also assign your new licenses via the assets tab!

![image](https://github.com/user-attachments/assets/9445be40-3457-42bd-801c-c5d5c37e09d2)

![image](https://github.com/user-attachments/assets/579cd542-23d7-49cd-b983-658cfe149b77)

![image](https://github.com/user-attachments/assets/e8733363-50d6-4e12-8308-93425ee9c9ca)

![image](https://github.com/user-attachments/assets/b126ae87-66c4-4ffb-b167-e42b7d828e58)

![image](https://github.com/user-attachments/assets/e1f62224-20fd-41f9-bfdd-8260311044fa)

![image](https://github.com/user-attachments/assets/50295830-9905-4561-8f12-1ac649fd3c7e)

![image](https://github.com/user-attachments/assets/44c92e43-f18b-4fd6-80a1-d85b7573f5f6)

![image](https://github.com/user-attachments/assets/30cfab91-0e45-45e3-ba5c-5f93af448ed7)


### Deliverable 1.  Provide Screenshots that show:
Your current vCenter summary page including version (your’s should show an 8.X version that proves you completed an update)
Summary page that shows active licensing


![image](https://github.com/user-attachments/assets/f5255e31-620b-4e00-8a72-de23734ca299)

![image](https://github.com/user-attachments/assets/25cea807-8f26-43e5-b6af-022eeaae5b1f)


***

# Step 4: SSO Integration

Join vCenter to your domain
* Be sure to double check your time server on vCenter & in your AD environment to make sure they are synching to the same NTP server!

1. Hint: Look into how the w32t service commands work


* Add the your.name.local SSO provider as default

1. In vCenter, go to: Administration->Single Sign On->Configuration

![image](https://github.com/user-attachments/assets/46f3f0b9-5917-475a-b278-58ac28ad74de)

![image](https://github.com/user-attachments/assets/4c6a028c-c3a7-430e-8b60-d697167d4195)


2. To join your domain in vCenter, you’ll enter creds for your domain admin!

![image](https://github.com/user-attachments/assets/d12442cd-d276-42c2-be4e-761278f3ca79)


* Reboot your vCenter Server once more for the identity source to be added

1. Use the management interface!! Don’t just unplug your server

![image](https://github.com/user-attachments/assets/5dfc789a-4ac1-44e7-a6e6-1e323b777dbd)


* Add yourname.local Domain Admins to the vCenter Administrators group

1. Make sure you’re selecting the right domain from the dropdown list

2. *Note: The video says that Native Windows AD Identity Sources will be deprecated, but in 8.0 you can still utilize IWA. Alternatively, AD over LDAP achieves the same thing, just requiring some additional configuration settings like the base distinguished name for users & groups.

![image](https://github.com/user-attachments/assets/ae3eb0a6-da70-4a51-9f97-7a38c9ef5bb6)

![image](https://github.com/user-attachments/assets/a4654d03-632f-4d10-81ee-caa3b2f98354)

![image](https://github.com/user-attachments/assets/c83dc079-8584-4976-9cc2-5652a1053a86)

![image](https://github.com/user-attachments/assets/52f0f0d7-ac4a-4d00-850f-6e6aafda7951)


* Logout and login using your named domain administrator

### Deliverable 2:
Shows you are signed into a named administrator ([yourname-adm@yourname.local](mailto:yourname-adm@yourname.local)) and show me your AD connection and identity provider. Upload this video in your text submission or provide a link to your video hosted on google drive or github.
Show your current updated version
Include in your video a walk through of your techjournal


![image](https://github.com/user-attachments/assets/bdc788af-245b-433e-bb9a-c80853fb92fe)

![image](https://github.com/user-attachments/assets/c3177b68-c1f9-481e-8bc4-d2110ddc7152)



