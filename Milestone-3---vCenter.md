# Installing vCenter - Upload ISO file to datastore2 and connect to CD/ROM drive

![image](https://github.com/user-attachments/assets/9e22687a-f6f1-48e1-a289-236fc292ce32)

# Nslookup super server - add entry in /etc/hosts

![image](https://github.com/user-attachments/assets/b9153975-2ec4-47bd-b862-651bf015dec5)
![image](https://github.com/user-attachments/assets/ba213da0-a197-4241-a0b1-39bbeb110f15)

# Install vCenter Server

* On introduction page of installer UI, hit "install", then next, then accept user license agreement. 

* vCenter Server Deployment Target page:
![image](https://github.com/user-attachments/assets/02a28feb-207e-44f0-a4c6-15e3ff1ed779)

* Accept Certificate -> Next

#

* Set up vCenter Server VM

![image](https://github.com/user-attachments/assets/a0d405e9-9c2a-4fb3-9f52-034f25e9b25b)

* Keep Deployment Size defaults

![image](https://github.com/user-attachments/assets/bd44fca3-40e2-4d12-8345-adf56be4e07b)

* Select Datastore, select largest drive, and enable thin provision

![image](https://github.com/user-attachments/assets/3b0dd0b2-e2e2-4954-a9fa-d8365f5e7e86)

* Configure Network Settings

![image](https://github.com/user-attachments/assets/17a362bb-3b22-44b1-8ea5-0220405f2046)

* After hitting Finish, will take some time to install

![image](https://github.com/user-attachments/assets/34bc1740-463a-4e85-92ee-d82623694c00)

* Start Stage 2 Installation

![image](https://github.com/user-attachments/assets/cfce48e3-1e79-4040-a9f9-14c35e6f2307)

* vCenter Server Configuration, add NTP Server:

![image](https://github.com/user-attachments/assets/21602e2a-b589-4621-965d-bbb45e4d50f6)

* SSO Configuration - create SSO password

![image](https://github.com/user-attachments/assets/dc57ce90-ceaf-4754-93c1-9b23c6860404)

* Uncheck "CEIP" box, next

![image](https://github.com/user-attachments/assets/ad1f3f5e-6f99-4b08-8be2-3f9b643d7e7a)

* Then hit Finish to finish the install, This will take some time to complete.

![image](https://github.com/user-attachments/assets/b1b6221a-b609-4235-9c03-fdacc2702d70)

* Stage 2 Complete

![image](https://github.com/user-attachments/assets/71d51d70-e93d-4f63-b207-b3a9ac8dbb9e)

* Now I can access vCenter through "vcenter.brandon.local"

![image](https://github.com/user-attachments/assets/a4c8639f-10b4-4209-886a-f6ac1549b6b7)


