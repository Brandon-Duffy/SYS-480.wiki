# Updating vCenter - Access Management Interface

* To access the management interface, I used my vCenter address and added port 5480 at the end, "https://vcenter.brandon.local:5480/ui/update" Then went to "Updates" -> "Available Updates". I went for the latest version, 8.0.3.00000.

![image](https://github.com/user-attachments/assets/b612cb88-d45e-4cac-aa99-099a32d448ac)

* Select "Stage and Install" once update is selected.

* Accept End user license agreement, and same as last lab, opt out of CEIP. Finish.

![image](https://github.com/user-attachments/assets/58354904-8142-4050-99d8-dbf80c4f2554)

* This will take some time to complete

* Unfortunately mine crashed while updating where I had to delete my VM and re-do milestone 3... don't forget snapshots.


# Create DataCenter "SYS480"

* On vCenter home, right click on your named host, then "New Datacenter"

![image](https://github.com/user-attachments/assets/dfd0d76f-f383-4817-9821-406611d985b7)

* Click, name SYS480. Right click on new store, "Add Host". 

* Enter IP of ESXi 

![image](https://github.com/user-attachments/assets/4d16f1fe-3551-481d-a0f3-86f25b784934)

* Enter root credentials

![image](https://github.com/user-attachments/assets/4dfa243b-dd65-469e-a4f1-4e196d5885f0)

* Run through rest of wizard, keep defaults. At the end, vCenter will recognize our VMs on ESXi.

![image](https://github.com/user-attachments/assets/bfc75d45-a053-4254-a3fe-b3e8f51a39a9)

# Add Licenses

![image](https://github.com/user-attachments/assets/14f38c35-5da6-4582-ac0e-edb6294f9c22)

* vSphere License:
![image](https://github.com/user-attachments/assets/a1abd4a8-4656-4a14-88f8-40c27dfd3e8f)


*vCenter License:

![image](https://github.com/user-attachments/assets/f9d86cde-41b4-4668-8ee6-4f0329eddea5)


# Join vCenter to brandon.local

* Go to "Administration" settings, scroll down to "Single Sign On", click "Configuration"

![image](https://github.com/user-attachments/assets/f9245d27-bfb1-4f50-8cdb-7fa19605687f)

* Select "Active Directory Domain" under Identity Provider tab. Join AD

![image](https://github.com/user-attachments/assets/6bd909ed-684f-4e10-922e-408b27e0dbc5)

* Reboot vCenter Server. After reboot, I am connected.

![image](https://github.com/user-attachments/assets/406a93f2-bdb0-4643-8798-139348fc1cf3)

# Add Domain Admin to vCenter Admin group

* On the same tab, select Identity Sources -> Add

![image](https://github.com/user-attachments/assets/f8f916de-7f96-4075-9f69-e285a0659c64)

* Change domain to Windows domain, brandon.local, and add Administrator, vsphere-ui-X, and Domain Admins.

![image](https://github.com/user-attachments/assets/4fb1a284-bd33-4ba9-a5cd-b245f65acbb8)

* When that is done, test by signing into vSphere with the domain account.

![image](https://github.com/user-attachments/assets/67bab71c-4afa-4f7b-bee5-b24928a6249d)









