## USE ANSIBLE TO ADD A NEW WINDOWS DOMAIN USER:


- ansible controller must have "pywinrm" installed

- window vms must have WinRM enabled and configured

- Ansible inventory file that lists the windows machines is essential

- Admin Rights on windows machines (already have I assume)

****
- ansible.windows.win_user manages **only** regular users. **Not domain users**

****

 # win_domain_user playbook:

- name: Create a domain user
  hosts: #whatever the domain controller is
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
Step by Step:

# Basic WinRM setup on the Windows side:

## Enable WinRM service and configure HTTP listener
Enable-PSRemoting -Force

## Open firewall port 5985 (HTTP) or 5986 (HTTPS)
New-NetFirewallRule -DisplayName "WinRM HTTP" -Direction Inbound -LocalPort 5985 -Protocol TCP -Action Allow

## Allow local account token filtering (critical for authentication)
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" -Name "LocalAccountTokenFilterPolicy" -Value 1

# Also on Windows side: HTTPS Listener (optional but supposedly recommended):
# Create self-signed certificate
$cert = New-SelfSignedCertificate -DnsName $env:COMPUTERNAME -CertStoreLocation Cert:\LocalMachine\My

# Configure HTTPS listener
# Create self-signed certificate
$cert = New-SelfSignedCertificate -DnsName $env:COMPUTERNAME -CertStoreLocation Cert:\LocalMachine\My

# Configure HTTPS listener
## Create self-signed certificate
$cert = New-SelfSignedCertificate -DnsName $env:COMPUTERNAME -CertStoreLocation Cert:\LocalMachine\My

## Configure HTTPS listener
New-Item -Path WSMan:\LocalHost\Listener -Transport HTTPS -Address * -CertificateThumbPrint $cert.Thumbprint -Force

# Set up Ansible Control node on Ansible side:
## Install Ansible and WinRM support
pip3 install ansible pywinrm

## Install Microsoft AD collection
ansible-galaxy collection install microsoft.ad

# inventory.yml is already set up and win_domain_user playbook is mentioned earlier

# Run playbook
ansible-playbook -i inventory.yml "create_user playbook" --ask-vault-pass
