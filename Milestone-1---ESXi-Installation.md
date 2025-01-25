# Documentation

Access SuperMicro through iKVM - IP Address: 192.168.3.152

Select F2 to change network settings, my host is now 192.168.3.202. Once this is set, select Y to update network settings. 202 is the IP address to access VMware.
![image](https://github.com/user-attachments/assets/a5181bc9-ccdc-4308-b914-5e35f21fe15f)


# Datastores
Done by selecting 'New Datastore' and run through the simple GUI. Only needed if you have a second drive on the Super Micro which mine does.
![image](https://github.com/user-attachments/assets/b17cc3ed-6c19-43a2-9397-eff2d4060e28)

I downloaded ISOs for Vyos and Xubuntu from their official websites and uploaded them to datastore2:
![image](https://github.com/user-attachments/assets/b0060d03-2a06-4217-a3a6-f493ac2e7f5a)

# Networking
Create a virtual switch, go to networking tab and add standard virtual switch. Named '480-WAN' and removed the uplink:
![image](https://github.com/user-attachments/assets/e3c72843-5233-4dfe-b7e5-c1a29a0e8f61)

Then add port group:
![image](https://github.com/user-attachments/assets/b8925b2d-29b3-4daf-a361-85a4ecaa6e02)


# Creating New Virtual Machines
Click on 'Create/Register VM' and go through the GUI for creating new VMs.
![image](https://github.com/user-attachments/assets/095c2ea2-942c-465e-a0f2-4a36b975111c)

Per Devin's video, create with these configs:
![image](https://github.com/user-attachments/assets/b215ef87-e729-4f72-99c3-1800e216dcf9)

Once 480-fw is created, load the vyos ISO and power on machine. Once logged into Vyos, enter command 'install image': I used default options. Once done, reboot system.
![image](https://github.com/user-attachments/assets/3adea8e6-150f-4eab-9b18-6f161a2b924a)


Vyos already has HW-IDs on eth0 and eth1, these need to be removed. 
'delete interfaces ethernet eth0/1 hw-id' commit save

'set interfaces ethernet eth0 address dhcp'
'set service ssh listen-address 0.0.0.0' commit save

Once powered off, remove CDROM. Change to Host Device, then take a base snapshot of Vyos(480-fw)

Once snapshot is done, power back on and change second network to 480-WAN

Once booted, can see DHCP works:
![image](https://github.com/user-attachments/assets/4e46ef12-4cb5-4d14-b717-b247e6f5479c)


Now we need to change eth0 and eth1 addresses. For me, my eth0 address is 192.168.3.12/24. Commit save that change
'set interfaces ethernet eth0 address 192.168.3.12/24'

To see if that change works, ping the 'room gateway' address of '192.168.3.250'. It works.

Next set protocol for room gateway:
'set protocols static route 0.0.0.0/24 next-hop 192.168.3.250'
![image](https://github.com/user-attachments/assets/817a9046-e204-4e02-93e5-57ab97691c11)


Add the DNS name servers with:
'set system name-server 192.168.4.4 (then 192.168.4.5)'
'set service DNS forwarding listen-address 10.0.17.2'
'set service dns forwarding allow-from 10.0.17.0/24'
'set service dns forwarding system'
'set service dns forwarding listen-address 10.0.17.2'
'set service dns forwarding allow-from 10.0.17.0/24'
'set service dns forwarding system'
'set nat source rule 10 source address 10.0.17.0/24'
'set nat source rule 10 outbound-interface eth0'
'set nat source rule 10 translation address masquerade'
'set system host-name 480-fw'

Ping google.com for connection, mine works. 

![image](https://github.com/user-attachments/assets/fd7b8ccf-0ce5-43db-9494-11feeac61f60)
![image](https://github.com/user-attachments/assets/ef58c907-1641-4957-9ced-af6ed3daa4fe)


# Configuring Xubuntu

Create VM same as before, add the xubuntu ISO file.

Install xubuntu with defaults.

Pull and run install script provided, then shutdown. Edit VM settings, remove CDROM from ISO to Host Device.

Create snapshot.

Edit settings again, change Network Adapter to 480-WAN, turn on.

With default config of xubuntu, my created account is already the root account.

Xubuntu network settings:
![image](https://github.com/user-attachments/assets/7bc1f33d-9448-4142-920e-d26ddc25f68c)



# Deliverables

* Video demonstrating xubuntu-wan tracepath to champlain.edu with 4 hops, print out IP addresses
* Named xubuntu-wan administrative user
* (IP is 10.0.17.100)
* Browse to or curl champlain.edu

* At the end of video, show a walk through of the wiki content created in support of this milestone to include detailed configuration and build steps to include links to any configuration file generated, and a chronological diary of events by day that indicate things accomplished.



[Milestone Video](https://drive.google.com/file/d/1bmq0zfPKV_tDaDT6rVQzeQqMyy3QOgW7/view?usp=drive_link)