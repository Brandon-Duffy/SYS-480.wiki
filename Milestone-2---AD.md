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


