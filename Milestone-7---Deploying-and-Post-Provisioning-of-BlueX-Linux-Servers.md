# Download Linux ISO and create a Base VM
* Thin provisioned

![image](https://github.com/user-attachments/assets/e0edfdc3-03f3-4846-b50c-9daa3f03a429)

* Uploaded ISO to datastore2

![image](https://github.com/user-attachments/assets/9f2e2b3b-dc31-4668-a919-a9c735ba098d)

![image](https://github.com/user-attachments/assets/cc77515a-45d7-424b-a062-3a70c923324c)

* Ran [this script](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh) on the new VM

# Created DHCP playbook

* Used vyos_config

![image](https://github.com/user-attachments/assets/07aa7299-cd9a-46e8-913c-ede624cec4df)

![image](https://github.com/user-attachments/assets/040ab568-46a9-4205-94b6-ae260b4de07f)

* Result of `show configuration` on blue-fw

![image](https://github.com/user-attachments/assets/2ec2bbe7-7297-4072-8629-9f29244b852b)


# Use 480-utils to create Linked Clones of Rocky VM, creating rocky1/2/3

* Created a snapshot named "Base" so i can use my function

![image](https://github.com/user-attachments/assets/d1dbf0d0-38b3-4cd4-9dd6-b51464c179f1)


# Had to download Ubuntu24.04.2 LTS Server ISO

* Same as above, download then upload to datastore2. Created a new VM from that ISO, used the previously mentioned script on the base VM and then created a snapshot to then clone it. 

* With that new VM, i cloned it to create ubuntu1/2

![image](https://github.com/user-attachments/assets/c2c02d06-9f20-452f-894a-8de4153f2521)

* Changed Rocky+Ubuntu hostnames to match VM names

# Set the networks of new VMs to BLUE-LAN-NW

* Used Set-Network function to set all new VMs to BLUE-LAN-FW: (Only one image, but all done through function)

![image](https://github.com/user-attachments/assets/fa29d37c-c5eb-476d-8d6e-c7968ad9b5ce)


* Post Rocky Playbook

![image](https://github.com/user-attachments/assets/fe5ab360-fc63-4b56-9592-7a0768d77eb1)

![image](https://github.com/user-attachments/assets/b75c7939-cc18-4b6c-9cf4-0841872692e5)

* Running Post deployment playbook against Ubuntu1/2
![image](https://github.com/user-attachments/assets/d6ecd380-d63c-41c1-8059-11b5052ca217)

![image](https://github.com/user-attachments/assets/34fa0bb4-0b7e-4004-ba1d-3cc7bc750ba8)

For some reason, when I initially created my Ubuntu hosts, they both held the same IP. The hostname was also changed on ubuntu1 to ubuntu2. After rebooting both, the original ubuntu1 was set to the ubuntu2 IP of 10.0.5.31:

![image](https://github.com/user-attachments/assets/eb447884-f97b-45b0-bdc2-ba3497607c8a)


* I've reverted snapshots, and ran the playbook again against ubuntu1 only, leaving ubuntu2 powered off:

![image](https://github.com/user-attachments/assets/c39279ce-56f5-4082-b219-4c478e4ed6f4)

![image](https://github.com/user-attachments/assets/b359e24f-f796-4935-ac55-af8b918f8695)

* Fix is to run the playbook against the specific host

* Ubuntu1:
![image](https://github.com/user-attachments/assets/6d5e9d99-bbfc-4d2c-b925-8100f538b055)
![image](https://github.com/user-attachments/assets/75ec48b0-4ff1-4079-944b-ee58c2f1104f)
![image](https://github.com/user-attachments/assets/1804d9d8-52d4-4985-b733-79366d0f79fa)


* Ubuntu2:
![image](https://github.com/user-attachments/assets/da55a7ed-07f1-4260-99a4-7ed79a258269)
![image](https://github.com/user-attachments/assets/12bc90c8-9c06-481f-a4b6-7581e072c286)
![image](https://github.com/user-attachments/assets/637047a8-f8ab-49ff-9613-de2fd2018fd5)






