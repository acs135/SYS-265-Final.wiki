## USE ANSIBLE TO ADD A NEW WINDOWS DOMAIN USER:


- ansible controller must have "pywinrm" installed

- window vms must have WinRM enabled and configured

- Ansible inventory file that lists the windows machines is essential

- Admin Rights on windows machines (already have I assume)

****
- ansible.windows.win_user manages **only** regular users. **Not domain users**

****

win_domain_user playbook:

---
- name: Create a domain user in Active Directory
  hosts: #whatever the ansible controller is
  gather_facts: no

  vars:
    domain_username: "newuser"
    domain_password: #doesnt matter specifically

  tasks:
    - name: Create domain user
      win_domain_user:
        name: "{{ domain_username }}"
        password: "{{ domain_password }}"
        firstname: "New"
        surname: "User"
        user_principal_name: "{{ domain_username }}@yourdomain.local"
        path: "CN=Users,DC=yourdomain,DC=local"
        state: present

****