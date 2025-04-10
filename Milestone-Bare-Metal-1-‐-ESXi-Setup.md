 Week 1 & 2

# Setup

## Part 1 - Rufus


Once getting a USB, download and open Rufus from the Microsoft Store.

![{BC311298-A3C8-4D79-B835-8EA359F6264A}](https://github.com/user-attachments/assets/0e81fb49-e4cd-4da2-a3da-ec8023783cf3)


With Rufus, we will put our ESXi Installer from CYBER_SHARE onto it.


![{30974D80-F1C3-42FE-A825-C91245851102}](https://github.com/user-attachments/assets/d051b5bc-9684-4849-954c-a572a1fe0221)


Now you're ready to unplug the USB and plug it into your SuperMicro.


![{41F62726-7DF5-40F0-8C2B-3F9BDDB27A02}](https://github.com/user-attachments/assets/2e5cb8d5-cd6f-4069-9094-b289ea760b34)


![{C23839F1-496E-4A51-A725-543C3CF4E30C}](https://github.com/user-attachments/assets/05a924ce-e0f7-4ac5-87e5-2c5c559651a8)


***


## Part 2 - IPMI


After getting your credentials, log on, then get to iKVM/HTML5, and launch.


![{B0888A34-00C2-4C8E-803B-9A8FFB6370F2}](https://github.com/user-attachments/assets/2b8b44a5-d0cf-483c-9653-8c293011c5e7)


After launching, you will want to power cycle your machine by clicking Set Power Reset.

![{C668A5E0-26CD-4196-BEAE-D751EFA10657}](https://github.com/user-attachments/assets/3efe8d51-17ec-4a99-8d40-8e54cd961cd1)


Spam click f11 


![{31676073-5F3F-472E-A2DC-FF9E210FBAB3}](https://github.com/user-attachments/assets/0346858c-c6ae-49e4-8793-76622d03ca10)

Overwrite datastore

![image](https://github.com/user-attachments/assets/1fd2c1bb-8b40-4326-9a6d-1d8a9fbcf9e0)


![image](https://github.com/user-attachments/assets/a62745e7-546f-45ae-b8ec-bf1726ba50f8)


set root password

![image](https://github.com/user-attachments/assets/18020461-49eb-437e-b66d-8a9903c99b42)


confirm install

![image](https://github.com/user-attachments/assets/98cb3356-a55b-4290-8f77-04df4e507a00)


Successs! now reboot (don't press f11)

![image](https://github.com/user-attachments/assets/3f669cba-8415-4068-888c-1ded3caae09e)


***

When it is finished loading, press f2 and we will configure! (log in with root password)

![image](https://github.com/user-attachments/assets/6e0626d7-33e9-4556-8ca0-82f99ce776e5)


Start off by going into Configure Management Network.

![image](https://github.com/user-attachments/assets/17f06f25-ec21-4831-98aa-c3a286503103)


Go to Network Adapters and hit enter

![image](https://github.com/user-attachments/assets/2130188b-3eed-47ee-80a3-1d8192296611)


Make sure our connected one is selected

![image](https://github.com/user-attachments/assets/92b30c63-6550-4f72-b768-a94f282ed714)


Configure our IPv4 address to match our assigned address

![image](https://github.com/user-attachments/assets/5c21ae7c-ac41-4a79-8a6b-4c54113c65c1)



Restart our Management Network

![image](https://github.com/user-attachments/assets/1b41c9c1-25b7-4516-a9b6-b111385ab675)

![image](https://github.com/user-attachments/assets/d5748429-8455-437c-9434-82536f8a855c)



***

## PT 3 ESXI

We can now head over to 192.168.3.208 

![image](https://github.com/user-attachments/assets/a975df69-a722-4d9d-9a50-d31e07a57a27)


Log in with your root account from IPMI

![image](https://github.com/user-attachments/assets/d84db9fe-665c-4b30-a6ab-da752af4586e)



For the sake of keeping track of things, ease, and good management, we will be renaming our datastores to match our super number - which can be done by right clicking on the datastore and clicking 'rename'

![image](https://github.com/user-attachments/assets/ea4e48a5-49ce-44f5-bead-bc549efbde92)


If any of your datastores weren't cleared out by previous students, you can delete them now and add a new one. Mine were fine so I was set to go!

![image](https://github.com/user-attachments/assets/4b56f0b7-8421-4993-a65f-6fa6cf3b8548)




***

We will now create a virtual 480-WAN switch

![image](https://github.com/user-attachments/assets/f4a7a72b-80bf-40a8-823f-697e0f04b893)


Remove the uplink as we don't need it, add a name, and you're all set!

![image](https://github.com/user-attachments/assets/15797039-38c6-4f68-80a4-4a986636355c)

![image](https://github.com/user-attachments/assets/e7ac2971-aac3-48f3-8720-18466e95468f)


Lastly we are creating a new port group for our new switch

![image](https://github.com/user-attachments/assets/76161bc8-d698-4065-a517-a0d575e2333d)



***


## PT 4 Firewall


We will now be creating a new firewall VM


Select Create a new virtual machine 

![image](https://github.com/user-attachments/assets/b6a43118-9512-4fea-9245-726810719671)


Then set a name, compatibility, OS family, and OS version

![image](https://github.com/user-attachments/assets/74456dd8-bb9b-4d38-b4fe-fcc6aad03109)


We will store it on our datastore 2

![image](https://github.com/user-attachments/assets/0d71a640-6d1d-4572-9aa4-a441c2c83f36)


Now customize - make sure to thin provision

![image](https://github.com/user-attachments/assets/5aabb726-f90d-4e89-ac2c-2307eec348ef)

