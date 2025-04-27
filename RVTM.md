
| Requirements | Description                                                                                                                                                                                                                                            | Test    |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------- |
| 1            | Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1.                                                                                                  | [1](#test-1) |
| 2            | DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1.                                                                                                  | [2](#test-2) |
| 3            | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems.                                 | [3](#test-3) |
| 4            | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook. | [4](#test-4) |
| 5            | MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure.  Your domain should be your groupname.local.  Join all Windows systems to the domain and at least one of your Linux systems.                         | [5](#test-5) |
| 6            | Create an AD security group called linux-admins.  Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).                                                                          | [6](#test-6) |
| 7            | Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)                                                                                                                                                                       | [7](#test-7) |
| 8            | Create a Domain Group Policy that allows W1 + W2 to remote desktop between one another.                                                                                                                                                                | [8](#test-8) |
| 9            | Create a Domain Group Policy that applies corporate wallpaper to W1 + W2 + MGMT1.                                                                                                                                                                      | [9](#test-9) |
| 10           | Create a Domain group policy that moves W1 and W2 user profiles and home directories to a DFS share.                                                                                                                                                   | [10](#test-10) |
| 11           | Use Ansible to install an apt-package.                                                                                                                                                                                                                 | [11](#test-11) |
| 12           | Use Ansible to install a yum package.                                                                                                                                                                                                                  | [12](#test-12) |
| 13           | Use Ansible to add a new Linux local user can be an SSH user or one with a password.                                                                                                                                                                   | [13](#test-13) |
| 14           | Use Ansible to add a new Windows domain user.                                                                                                                                                                                                          | [14](#test-14) |

# Test 1
![image](https://github.com/user-attachments/assets/a2bc7c17-c15e-4e2b-87ba-52a4ec8b58e2)

![image](https://github.com/user-attachments/assets/04332b85-794f-4a3e-8b0b-57a10af05613)

![image](https://github.com/user-attachments/assets/92d80e17-bafd-4080-aff4-57e24308790c)

![image](https://github.com/user-attachments/assets/0fc78bf3-17c1-4f9a-ab7d-437a24215dc5)


### DC 2 Down

![image](https://github.com/user-attachments/assets/760ea5fe-5962-4d21-88af-60d069d65860)

![image](https://github.com/user-attachments/assets/e13199f4-3324-45b0-b85d-d634d3856ee0)

![image](https://github.com/user-attachments/assets/0289343a-032a-4cbf-9754-02b1c754eca0)

![image](https://github.com/user-attachments/assets/6af23c69-1c11-475f-85a1-cdf4949c8e46) 

# Test 2
### DHCP 1 Down

![image](https://github.com/user-attachments/assets/2603984d-81ad-4b66-8e86-56f2239b1e2d)

### DHCP 2 Down

![image](https://github.com/user-attachments/assets/5ff35b4f-b2db-4724-8f69-a7f832e9f8f9)

# Test 3
<img width="823" alt="Screenshot 2025-04-27 at 6 10 47 PM" src="https://github.com/user-attachments/assets/3d47f5a8-0fbb-4f98-a5f7-89cae98d5408" />

<img width="348" alt="Screenshot 2025-04-27 at 6 11 08 PM" src="https://github.com/user-attachments/assets/118d03e3-a6b7-4ac4-8353-da512f399a7f" />

# Test 4
![image](https://github.com/user-attachments/assets/a80bfdb2-82fb-4ca3-9ecb-f69ced041e1a)

![image](https://github.com/user-attachments/assets/32d9f7fa-c2dc-4fff-8bd5-5ccb286206c7)

# Test 5
![image](https://github.com/user-attachments/assets/9c258733-a8cc-4dea-b709-54b28b9d73d1)

# Test 6
![image](https://github.com/user-attachments/assets/717bedea-1348-4c91-af4b-73d583bd22f9)

## Cat /etc/sudoers:  
![image](https://github.com/user-attachments/assets/dee1100a-f732-4ae1-bca7-b6371f11f820)

![image](https://github.com/user-attachments/assets/f0e8c2a5-b74f-465f-a9f3-d6f52027da25)

# Test 7
![image](https://github.com/user-attachments/assets/7aabb9ed-2a31-4782-8cad-d2e3402f5142)

![image](https://github.com/user-attachments/assets/f35ca804-4fa1-4c43-a84e-78dcf5abe405)

![image](https://github.com/user-attachments/assets/d2b736e7-b2dd-4fdc-bafc-98bc7793cbe7)

# Test 8
![image](https://github.com/user-attachments/assets/c3637de4-7b86-4758-bab3-a753a07c376d)

![image](https://github.com/user-attachments/assets/6f77a0c9-c5ae-480d-9c50-634b2d368b87)

![image](https://github.com/user-attachments/assets/b363062a-41cd-4789-afb8-3e7409987c69)

# Test 9

![image](https://github.com/user-attachments/assets/98d7cd6a-347c-418d-86a8-e1b2c17aac43)

![image](https://github.com/user-attachments/assets/d91f1870-c549-4c94-a6ef-d95fce12aca3)

![image](https://github.com/user-attachments/assets/fae0a6d1-7353-4f3e-a6d6-3b9dd061cdfa)


# Test 10
## Shares:  
<img width="531" alt="Screenshot 2025-04-27 at 7 44 34 PM" src="https://github.com/user-attachments/assets/433d6f7c-54f5-40b8-83b1-037c3979a371" />

<img width="585" alt="Screenshot 2025-04-27 at 7 44 48 PM" src="https://github.com/user-attachments/assets/c8f1aa14-ac84-406d-985a-729846ce3cbc" />

## User Config:  
<img width="403" alt="Screenshot 2025-04-27 at 7 45 10 PM" src="https://github.com/user-attachments/assets/41a5d3fe-f7eb-470e-aa97-78fa974dfa1b" />

## Replication:  
<img width="715" alt="Screenshot 2025-04-27 at 7 45 42 PM" src="https://github.com/user-attachments/assets/9af09e62-fc3f-4ace-919b-68f37dd14f00" />

<img width="779" alt="Screenshot 2025-04-27 at 7 46 03 PM" src="https://github.com/user-attachments/assets/a6a4c37a-b342-49d5-bad4-049be016b827" />

<img width="750" alt="Screenshot 2025-04-27 at 7 46 13 PM" src="https://github.com/user-attachments/assets/9ed9feea-4079-4726-936a-f47da9dfd233" />

## User Profiles in DFS share:  
<img width="514" alt="Screenshot 2025-04-27 at 7 46 31 PM" src="https://github.com/user-attachments/assets/7f5d76d5-4f93-44b9-8870-ecb914d60184" />

<img width="642" alt="Screenshot 2025-04-27 at 7 46 42 PM" src="https://github.com/user-attachments/assets/9d7df6a8-39aa-45c6-9c5f-1e49b10a03f2" />

# Test 11
<img width="881" alt="Screenshot 2025-04-27 at 5 18 19 PM" src="https://github.com/user-attachments/assets/a564aa9e-c619-4a61-a82e-49e1eee02631" />

<img width="351" alt="Screenshot 2025-04-27 at 5 22 26 PM" src="https://github.com/user-attachments/assets/51102c4a-a00b-40b3-99f4-c333bfeea108" />

<img width="877" alt="Screenshot 2025-04-27 at 5 22 55 PM" src="https://github.com/user-attachments/assets/6c01f9cd-7c91-421e-a9d3-133763bfb719" />


# Test 12
<img width="530" alt="Screenshot 2025-04-27 at 5 29 58 PM" src="https://github.com/user-attachments/assets/4af8076c-f0e0-440e-9987-81b85da687e8" />

<img width="418" alt="Screenshot 2025-04-27 at 5 31 21 PM" src="https://github.com/user-attachments/assets/3db9e956-d88a-45b1-9f11-5111b9afdd0e" />

<img width="631" alt="Screenshot 2025-04-27 at 5 30 55 PM" src="https://github.com/user-attachments/assets/3a048383-fa0c-4419-843e-5d783e056eeb" />

# Test 13
<img width="520" alt="Screenshot 2025-04-27 at 5 53 40 PM" src="https://github.com/user-attachments/assets/83071e43-68d5-4ee6-b917-c5a3e4a5578d" />

<img width="466" alt="Screenshot 2025-04-27 at 5 59 45 PM" src="https://github.com/user-attachments/assets/159cd4ff-7f44-4fe1-9213-9d15e8cdb17b" />

<img width="1110" alt="Screenshot 2025-04-27 at 6 00 15 PM" src="https://github.com/user-attachments/assets/34bc4af8-925e-4391-ab46-833973fc15ab" />

<img width="520" alt="Screenshot 2025-04-27 at 6 00 44 PM" src="https://github.com/user-attachments/assets/f76ab7e4-de42-4772-b0d7-7f4eeeae9a41" />

# Test 14

<img width="696" alt="Screenshot 2025-04-27 at 7 09 55 PM" src="https://github.com/user-attachments/assets/4e7d6044-215b-433a-bf24-ea0764410a9e" />

<img width="606" alt="Screenshot 2025-04-27 at 7 10 28 PM" src="https://github.com/user-attachments/assets/21fcbc64-c91e-45f4-b5f9-3239d39b4267" />

<img width="730" alt="Screenshot 2025-04-27 at 7 10 44 PM" src="https://github.com/user-attachments/assets/1ef09d7c-dd66-4d0f-a028-6e5b609033e8" />

<img width="1122" alt="Screenshot 2025-04-27 at 7 11 39 PM" src="https://github.com/user-attachments/assets/75b62e3e-1105-4728-a5dc-765c4dee3019" />

<img width="598" alt="Screenshot 2025-04-27 at 7 11 58 PM" src="https://github.com/user-attachments/assets/fda4be13-485d-4555-9eba-15ece5950ed5" />

<img width="381" alt="Screenshot 2025-04-27 at 7 12 12 PM" src="https://github.com/user-attachments/assets/68f95770-39f3-493f-9cb9-4f0c273f232a" />
