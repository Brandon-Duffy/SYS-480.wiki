# Installing Win Server 2019 Step 1 - Pull ISO to datastore on ESXi

ISO grabbed from X:\ISOs\S25\SYS480\"Windows server.xxxxx" -> Uploaded to datastore2.

![image](https://github.com/user-attachments/assets/afd7dd11-3076-45fb-9954-b2397542e2e9)

# Create new VM - 4GB RAM, 90GB HDD, Network Adapter on VMNet for now.

Compatability = ESXi 7.0, Guest OS = Windows, Guest OS Version = Microsoft Windows Server 2019 (64-bit). Storage set on datastore2, thin provisioned.

Select thin provision, then Standard - Desktop Experience.

Once Install is complete and it asks to set the admin password, do not set it, rather enter the audit mode with CTRL+SHIFT+F3.

Once in Audit Mode, do not touch the small open dialogue ("System preparation tool") for now.

Then, open PowerShell and enter 'sconfig'.
Select 5: Change to manual windows updates
Select 9: change timezone to eastern
Select 6: Install updates - ALL. This will take multiple reboots. (Potentially up to an hour)


Once complete, install VMware tools by right-clicking on the host console -> Guest OS -> Install VMware Tools.

# Sysprep script

PShell = "wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 > windows-prep.ps1"

Run each line individually, in order. 

![image](https://github.com/user-attachments/assets/5a43d2e2-a49a-40db-9807-4e29677362a4)

Once at highlighted command, pause, and reboot system. Once up, enter the rest of the commands. The system will be rebooted and audit mode will not auto start, meaning sysprep has completed.

Shutdown and remove the CD/ISO from the VM in Vm settings in ESXi, power it off, then make a snapshot named 'Base'



# Configure AD from Xubuntu-WAN SSH into Administrator AD Account

Change DC1 Network settings to:
IPv4 - 10.0.17.4/24
Gateway - 10.0.17.2

Then SSH from Xubuntu

# AD Configuration Documentation

Change computer name to "dc1-brandon"

![image](https://github.com/user-attachments/assets/4cbdeb24-0d91-4615-ae62-7ad23eb69190)

Install AD-Domain-Services

![image](https://github.com/user-attachments/assets/9474b7b9-5578-4ffb-b623-4e3718473b6f)

Create ADDS Forest

![image](https://github.com/user-attachments/assets/8b4671ad-3d61-4e4a-b47d-90d8ca823208)

Add DNS primary zone and then install DNS feature to include management tools. VM will take some time to restart.

![image](https://github.com/user-attachments/assets/2ff2db49-30b0-4e05-bc18-7b0461f3f027)

Create A and PTR records for "vcenter.brandon.local", 480-WAN as 10.0.17.2, xubuntu-wan at 10.0.17.100, dc1 (only PTR record) at 10.0.17.4

![image](https://github.com/user-attachments/assets/529cc653-247a-480c-b55d-1bb6d1f80b23)

I mistakenly added the 10.0.17.2 address to dc1-brandon, had reset VM.
![image](https://github.com/user-attachments/assets/26b3aab1-fd10-4b14-9027-7a23aed2035a)


Create Domain Admin Account:

![image](https://github.com/user-attachments/assets/bd043eb6-5a9c-4fbd-8250-ce7c5ad0dfcb)

Enable Remote Desktop Via PowerShell:

![image](https://github.com/user-attachments/assets/48140559-3eaa-4fbb-898d-d93ee7b74889)

Install DHCP Services:

![image](https://github.com/user-attachments/assets/4506e12e-36ae-4848-80fb-a41a5c470673)

Create DHCP Scope from 10.0.17.101-150, router 10.0.17.2, DNS server 10.0.17.4:

![image](https://github.com/user-attachments/assets/e44bfd76-3257-44d4-8a29-e203b6b0e70a)


