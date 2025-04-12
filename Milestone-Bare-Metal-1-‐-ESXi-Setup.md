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


Spam click f11. 


![{31676073-5F3F-472E-A2DC-FF9E210FBAB3}](https://github.com/user-attachments/assets/0346858c-c6ae-49e4-8793-76622d03ca10)


Overwrite the datastore.

![image](https://github.com/user-attachments/assets/1fd2c1bb-8b40-4326-9a6d-1d8a9fbcf9e0)


![image](https://github.com/user-attachments/assets/a62745e7-546f-45ae-b8ec-bf1726ba50f8)


Set root password.

![image](https://github.com/user-attachments/assets/18020461-49eb-437e-b66d-8a9903c99b42)


Confirm install.

![image](https://github.com/user-attachments/assets/98cb3356-a55b-4290-8f77-04df4e507a00)


Success! Now reboot (don't press f11).

![image](https://github.com/user-attachments/assets/3f669cba-8415-4068-888c-1ded3caae09e)


***

When it is finished loading, press f2 and we will configure! (log in with root password).

![image](https://github.com/user-attachments/assets/6e0626d7-33e9-4556-8ca0-82f99ce776e5)


Start off by going into Configure Management Network.

![image](https://github.com/user-attachments/assets/17f06f25-ec21-4831-98aa-c3a286503103)


Go to Network Adapters and hit enter.

![image](https://github.com/user-attachments/assets/2130188b-3eed-47ee-80a3-1d8192296611)


Make sure our connected one is selected.

![image](https://github.com/user-attachments/assets/92b30c63-6550-4f72-b768-a94f282ed714)


Configure our IPv4 address to match our assigned address.

![image](https://github.com/user-attachments/assets/5c21ae7c-ac41-4a79-8a6b-4c54113c65c1)



Restart our Management Network.

![image](https://github.com/user-attachments/assets/1b41c9c1-25b7-4516-a9b6-b111385ab675)

![image](https://github.com/user-attachments/assets/d5748429-8455-437c-9434-82536f8a855c)



***

## PT 3 ESXI

We can now head over to 192.168.3.208. 

![image](https://github.com/user-attachments/assets/a975df69-a722-4d9d-9a50-d31e07a57a27)


Log in with your root account from IPMI.

![image](https://github.com/user-attachments/assets/d84db9fe-665c-4b30-a6ab-da752af4586e)



For the sake of keeping track of things, ease, and good management, we will be renaming our datastores to match our super number - which can be done by right clicking on the datastore and clicking 'rename'.

![image](https://github.com/user-attachments/assets/ea4e48a5-49ce-44f5-bead-bc549efbde92)


If any of your datastores weren't cleared out by previous students, you can delete them now and add a new one. Mine were fine, so I was set to go!

![image](https://github.com/user-attachments/assets/4b56f0b7-8421-4993-a65f-6fa6cf3b8548)




***

We will now create a virtual 480-WAN switch.

![image](https://github.com/user-attachments/assets/f4a7a72b-80bf-40a8-823f-697e0f04b893)


Remove the uplink as we don't need it, add a name, and you're all set!

![image](https://github.com/user-attachments/assets/15797039-38c6-4f68-80a4-4a986636355c)

![image](https://github.com/user-attachments/assets/e7ac2971-aac3-48f3-8720-18466e95468f)


Lastly, we are creating a new port group for our new switch.

![image](https://github.com/user-attachments/assets/76161bc8-d698-4065-a517-a0d575e2333d)



***


## PT 4 Firewall


We will now be creating a new firewall VM.


Select Create a new virtual machine. 

![image](https://github.com/user-attachments/assets/b6a43118-9512-4fea-9245-726810719671)


Then set a name, compatibility, OS family, and OS version.

![image](https://github.com/user-attachments/assets/74456dd8-bb9b-4d38-b4fe-fcc6aad03109)


We will store it on our datastore 2.

![image](https://github.com/user-attachments/assets/0d71a640-6d1d-4572-9aa4-a441c2c83f36)


Now customize - make sure to thin provision.

![image](https://github.com/user-attachments/assets/5aabb726-f90d-4e89-ac2c-2307eec348ef)


Add our vyos Iso.

![image](https://github.com/user-attachments/assets/d9f06858-5a58-4c49-a118-925f538fa1a1)


It should now look something like this.

![image](https://github.com/user-attachments/assets/f867e9bb-3bf0-4f4f-bdb7-aa0ba22cebf4)

![image](https://github.com/user-attachments/assets/9b604bf9-2927-4254-9396-4b3b8ce4568b)

And click Finish.


***

Now we want to turn on and enter our Vyos box, and we will log in with default credentials and configure.

Once you log in, we will run the command `install image`.

![image](https://github.com/user-attachments/assets/d667ad8b-d5dd-4557-bc18-d89a3ee3ba53)


Enter 'yes'.

![image](https://github.com/user-attachments/assets/b2529694-50e4-49db-82b0-1aa6eef0d900)


Follow as below.

![image](https://github.com/user-attachments/assets/405fe746-0360-4791-95ff-c0ec72177066)

![image](https://github.com/user-attachments/assets/708df8b1-8cfe-4507-a5cc-5b8cc63fa5f9)

Change the password 


Keep clicking enter for defaults.

![image](https://github.com/user-attachments/assets/4aef5514-07e9-4361-be6a-e1a4c8cbb83e)


We will now reboot our box with the command `reboot`.

![image](https://github.com/user-attachments/assets/00363596-e730-4fa6-8499-a77ec7bc4e8e)


After reboot, log back in.



***


Run the command `configure` then `show interfaces`, this shows us if there are any addresses attached to the ethernet interfaces. If you have any, you can remove them by going into configure mode (if you haven't already) by running the command `configure` and then deleting them with the command `delete interfaces ethernet eth0 hw-id` and/or `delete interfaces ethernet eth1 hw-id`.

![image](https://github.com/user-attachments/assets/ef606de2-c370-4be4-9e54-5cb0ecdaa74e)

![image](https://github.com/user-attachments/assets/8d9f8394-8c9b-44d9-8756-a86efbf0fe90)

![image](https://github.com/user-attachments/assets/77b6b418-24d8-4497-9420-54f1a1f82a42)

To save our changes, you run the commands `commit` then `save`, which you need to run separately; if you run `commit save` you very well may not be committing or saving anything. 



***

Next, we will start off by setting up our ssh listen address. Remember to regularly run the `commit` and `save` commands. 

![image](https://github.com/user-attachments/assets/67500be9-ff37-4f4e-b29b-5cba01d64917)


Before we go any further, we will power off our box with the commands `exit` to leave configure mode, then `poweroff`. 

We are doing this to change some things externally, such as removing our cd-rom for future cloning purposes.


Go into our edit settings.

![image](https://github.com/user-attachments/assets/efa16788-ac33-462f-9506-421784c0ce90)


Change our CD/DVD drive to Host device instead of ISO.

![image](https://github.com/user-attachments/assets/4386ca04-cb10-45e1-b47b-858d4511d262)


Then, save and take a snapshot and name it accordingly.

![image](https://github.com/user-attachments/assets/eff3419a-e23d-4940-83f7-4cecb238ae1e)



We will also be changing our second network adapter to our 480-WAN.

![image](https://github.com/user-attachments/assets/9a3b3e5a-4864-412b-8f63-62f1f8bc91d2)



Now, we will be setting our ethernet IP addresses. 

Run the command `set interfaces ethernet eth0 address []` and `set interfaces ethernet eth1 address []` based on our network assignments.

![image](https://github.com/user-attachments/assets/3eec5c80-7153-4842-bb91-575042b5b435)


Commit and save.

![image](https://github.com/user-attachments/assets/625edd30-ce3e-4b90-b7bd-3a6fe5289e86)


Make sure you can ping the gateway!

![image](https://github.com/user-attachments/assets/f590a1f0-3f9e-4da5-9a7d-26ff251fe06d)


Set our next hop to be our gateway. 

![image](https://github.com/user-attachments/assets/4ae3061b-3dfd-474a-92d4-d614b9174881)


Add descriptions for our ethernet interfaces.

![image](https://github.com/user-attachments/assets/acc2cc3e-a64c-404a-9ae2-ff8ae858e3db)


Set our name server.

![image](https://github.com/user-attachments/assets/bf2bcdd2-6693-43f3-9038-e27093734670)


Set our DNS forwarding.

![image](https://github.com/user-attachments/assets/3fe1dca0-ddc6-4bf7-b560-609b69301e90)


We will be adding our first NAT rule.

![image](https://github.com/user-attachments/assets/68888880-db18-4c8f-bc1f-859f57002b4f)


And changing our host-name. 

![image](https://github.com/user-attachments/assets/ee62bd5b-6b8d-4d61-a1e6-e991a4bff348)



***


## PT 5 Ubuntu box


We will be creating a new Ubutu VM.

![image](https://github.com/user-attachments/assets/587d5ca3-a9d0-4dee-a7bf-840877785120)


Add its Name, Compatibility, OS family, and version.

![image](https://github.com/user-attachments/assets/5c7385f4-3540-4dfd-b26c-aa9330738f1d)


Add it to datastore 2.

![image](https://github.com/user-attachments/assets/baaad42b-4a89-47b7-9bdc-60c1dcbd9b99)


Customize settings.

![image](https://github.com/user-attachments/assets/408a5ed6-79eb-4ce2-9ff7-be65fcf81022)

![image](https://github.com/user-attachments/assets/7b7232f8-fc55-4ce3-8abf-582ff410952b)

![image](https://github.com/user-attachments/assets/5cd0cde8-48c7-4548-b317-0efbc58a1dda)

![image](https://github.com/user-attachments/assets/90be1b6b-59e1-4cd3-90b2-1c90b38b2d49)



Check for correctness.

![image](https://github.com/user-attachments/assets/ee428edc-222a-4296-9fc7-f2d473085732)

![image](https://github.com/user-attachments/assets/cfe11f17-bf43-4e74-bda9-19f6de795d90)


Click Finish.


Install.

![image](https://github.com/user-attachments/assets/ac3e0830-8ef7-4a73-83c0-ee037a11724c)

![image](https://github.com/user-attachments/assets/58c7f5d8-0377-4230-9e28-8d2b61ba95fe)

![image](https://github.com/user-attachments/assets/968f0bfe-927e-42b0-9064-98cbd52fdd4c)

![image](https://github.com/user-attachments/assets/3d614311-0649-4ecd-9a81-99cc09304881)

![image](https://github.com/user-attachments/assets/2873e08a-09a2-48c8-87c0-7c0c780d549f)

![image](https://github.com/user-attachments/assets/bd0f6725-72b1-4428-a10b-ae7266a598f7)

![image](https://github.com/user-attachments/assets/5510f5d4-a599-4dbf-b824-036bbc9f0460)

The password is the same as Vyos.

![image](https://github.com/user-attachments/assets/68c4f54e-f9c1-4990-8671-083b8e6882d9)

Then, restart as needed and switch from ISO.

![image](https://github.com/user-attachments/assets/eb97342f-a1eb-48db-b043-e88074f05b07)




Now that the installation is finished, we will be running a script for the base VM.

`#!/bin/sh`
`#script to prepare ubuntu desktop vm for linked cloning`
`apt-get update`
`apt-get upgrade`
`#chrome remote desktop`
`wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb`
`sudo apt install --assume-yes ./google-chrome-stable_current_amd64.deb`

`wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb`
`sudo apt install --assume-yes ./chrome-remote-desktop_current_amd64.deb`

`#open ssh`

`apt-get install -y open-vm-tools-desktop openssh-server`

`cat /dev/null > /var/log/wtmp `

`cat /dev/null > /var/log/lastlog `

`rm -rf /tmp/*`

`rm -rf /var/tmp/*`

`rm -f /etc/ssh/ssh_host*`

`rm -f /etc/udev/rules.d/70-persistent-net.rules`

`cat <<EOL | sudo tee /etc/rc.local`

`#!/bin/sh -e`

`test -f /etc/ssh/ssh_host_dsa_key || dpkg-reconfigure openssh-server`

`exit 0`

`EOL`

`echo xubuntu > /etc/hostname`

`apt-get clean`

`chmod +x /etc/rc.local`

`systemctl stop apt-daily-upgrade.timer`

`systemctl disable apt-daily-upgrade.timer`

`systemctl stop apt-daily.timer`

`systemctl disable apt-daily.timer`

`sudo apt autoremove -y`

`#truncate the machine id to avoid duplicate dhcp`

`#OM fixes`

`echo -n > /etc/machine-id`

`rm /var/lib/dbus/machine-id`

`ln -s /etc/machine-id /var/lib/dbus/machine-id`


![image](https://github.com/user-attachments/assets/ac9149e8-0555-43cf-9739-f98a1cbc04fb)

![image](https://github.com/user-attachments/assets/4d5bd216-5fc7-4ff1-a664-d904cc1fe749)

![image](https://github.com/user-attachments/assets/df13879b-10a7-485b-b55a-8ab86b447aeb)

![image](https://github.com/user-attachments/assets/9d52ebdf-0cef-44e3-9cc1-6a00eb91ca89)

![image](https://github.com/user-attachments/assets/cec8aeae-e0a2-4ab0-8987-e76119b3cf27)


Take a Snapshot.

![image](https://github.com/user-attachments/assets/cb6687ec-0171-4fb6-80c5-343342951e10)


Change your network adapter to WAN.

![image](https://github.com/user-attachments/assets/fcf70678-1983-4cd8-8334-07e19691a213)

Now, enter back into our box.


***


Configure our IP for our Xubuntu.

![image](https://github.com/user-attachments/assets/f1e689c6-9c69-4614-8662-25659318038b)

![image](https://github.com/user-attachments/assets/e111d0af-4f5f-474b-85db-2af53639cfe0)

And you're done!



***


Checks:

![image](https://github.com/user-attachments/assets/9ecb0a4c-4243-48ea-8bee-a64b61b0edee)


![image](https://github.com/user-attachments/assets/cfdd359a-4a95-4e71-a4ad-806d8e143c00)


![image](https://github.com/user-attachments/assets/3a6d34ad-3d52-4440-a8f0-5a5828964770)


![image](https://github.com/user-attachments/assets/bde5c2fc-6b16-4f3e-a089-70692b450f61)
