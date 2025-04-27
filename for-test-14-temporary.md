## USE ANSIBLE TO ADD A NEW WINDOWS DOMAIN USER:


- ansible controller must have "pywinrm" installed

- window vms must have WinRM enabled and configured

- Ansible inventory file that lists the windows machines is essential

- Admin Rights on windows machines (already have I assume)

****
- ansible.windows.win_user manages **only** regular users. **Not domain users**

****

 # win_domain_user playbook:
---
- name: Create a domain user
  hosts: **#whatever the domain controller is**
  tasks:
    - name: Ensure user exists
      community.windows.win_domain_user:
        name: bob
        password: "B0bP4ssw0rd"
        upn: bob@domain.local
        state: present
        firstname: Bob
        surname: Smith
        groups: Domain Admins  # Adds user to groups
        attributes:
          displayName: "Bob Smith"

****