# Ansible Dependencies 
(from video 4.2)


sudo apt install sshpass python3-paramiko git

![image](https://github.com/user-attachments/assets/e3ced327-94c5-4f72-8323-d7dcf901c385)

sudo apt-add-repository ppa:ansible/ansible

![image](https://github.com/user-attachments/assets/c5bafae3-9da0-4e50-8bb4-29dc62d5159a)

sudo apt update

![image](https://github.com/user-attachments/assets/23f13670-6123-41be-933b-9456418a3672)

sudo apt install ansible

![image](https://github.com/user-attachments/assets/c56b547c-a024-4ee9-8849-7df792e91cee)

ansible --version

![image](https://github.com/user-attachments/assets/31aae152-7386-4f9f-97b8-50eb17b27faa)



cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF

![image](https://github.com/user-attachments/assets/82d58c11-db29-4232-af44-9abe4487495d)



***


# PowerCLI Dependencies

## Powershell Snap

sudo snap install powershell --classic

![image](https://github.com/user-attachments/assets/5b64ac6f-7efd-40e9-9502-d048dc881678)

pwsh

![image](https://github.com/user-attachments/assets/a8e66b9b-f725-4f99-a82d-0c72577ee596)

Write-Host $PSVersionTable

![image](https://github.com/user-attachments/assets/ba320cbb-9a68-4e68-906a-d2ac4d6a21c6)



## PowerCLI Libraries

Install-Module VMware.PowerCLI -Scope CurrentUser

![image](https://github.com/user-attachments/assets/a17f269a-0975-4c9e-a6c8-e20bc0dc7d15)


Get-Module VMware.PowerCLI -ListAvailable

![image](https://github.com/user-attachments/assets/b3f1335a-be8e-47e3-ae9f-08660fce2ff0)

Set-PowerCLIConfiguration -InvalidCertificateAction Ignore

![image](https://github.com/user-attachments/assets/d405a4ca-f765-4cae-aba1-51ffbf25766f)

![image](https://github.com/user-attachments/assets/37e78cd8-5080-4fd8-8519-ca0e047e8486)


Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false

![image](https://github.com/user-attachments/assets/58c572f8-ca56-4e77-936f-5ecac73cb3e8)


***


![image](https://github.com/user-attachments/assets/e23ee38b-0a67-4d28-9261-e3e04408715c)

![image](https://github.com/user-attachments/assets/22c548a2-61fb-4255-af57-0d8c8467129c)


***
Troubleshooting: when trying to just type in my password for ainsley-adm into Connect-VIServer -Server $vcenter, it wouldn't accept it, but running ainsley-adm@ainsley.local, ran just as I needed!
***

![image](https://github.com/user-attachments/assets/20aba1d3-d48b-4527-aeed-cb9d46771190)

![image](https://github.com/user-attachments/assets/6d4037a5-d1a8-4a14-8dbd-57c2a5b921e0)

![image](https://github.com/user-attachments/assets/6626252b-0453-4a7f-a0f6-ace5d2ed7631)

![image](https://github.com/user-attachments/assets/6f1dc13f-a3b5-4a14-a6a4-babb21625a6e)

![image](https://github.com/user-attachments/assets/2a021e63-06f6-4c55-9b76-9609788cefdc)

![image](https://github.com/user-attachments/assets/5b18170e-aebf-46df-a3bf-e42ee5f18e82)

![image](https://github.com/user-attachments/assets/5db43523-f92f-4705-a8b2-8fc01029126d)

![image](https://github.com/user-attachments/assets/37828bbf-f9c8-408e-a7a9-5e01fa1a847e)

![image](https://github.com/user-attachments/assets/758e4323-cd24-45d6-bce7-b7d8a51c5b86)









### Deliverables (1 point)
A professional video demonstration that shows the following deliverables.  Make sure to include voice.
Technical Deliverables
From 4.2
Deliverable 2.  Show the extracted base VMs from vyos, dc1, and ubuntu.  Show the code you used to perform that extraction with a sample run.

4.3
Show the running linked clones. It should pick up a DHCP ip address on 480-WAN


Milestone Proof
Refer to the following [video](https://drive.google.com/file/d/11faQmK4z9Ys1sIVCFFboCJyU0FvIb245/view?usp=sharing).

Technical Documentation (1 point)
Include in your video a walkthrough of all the documentation created in support of this milestone to include a walkthrough of your chronological reflections.
