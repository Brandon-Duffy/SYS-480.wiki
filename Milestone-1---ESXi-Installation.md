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








# Deliverables

* Video demonstrating xubuntu-wan tracepath to champlain.edu with 4 hops, print out IP addresses
* Named xubuntu-wan administrative user
* (IP is 10.0.17.100)
* Browse to or curl champlain.edu

* At the end of video, show a walk through of the wiki content created in support of this milestone to include detailed configuration and build steps to include links to any configuration file generated, and a chronological diary of events by day that indicate things accomplished.