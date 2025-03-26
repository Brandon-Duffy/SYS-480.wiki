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


