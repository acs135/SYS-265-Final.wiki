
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

hi 

# Test 2


# Test 3


# Test 4


# Test 5


# Test 6


# Test 7


# Test 8


# Test 9


# Test 10


# Test 11
<img width="881" alt="Screenshot 2025-04-27 at 5 18 19 PM" src="https://github.com/user-attachments/assets/a564aa9e-c619-4a61-a82e-49e1eee02631" />

<img width="351" alt="Screenshot 2025-04-27 at 5 22 26 PM" src="https://github.com/user-attachments/assets/51102c4a-a00b-40b3-99f4-c333bfeea108" />

<img width="877" alt="Screenshot 2025-04-27 at 5 22 55 PM" src="https://github.com/user-attachments/assets/6c01f9cd-7c91-421e-a9d3-133763bfb719" />


# Test 12


# Test 13


# Test 14








