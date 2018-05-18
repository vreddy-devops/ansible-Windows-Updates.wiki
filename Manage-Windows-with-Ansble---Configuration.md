## Configure Ansible control Machine
Ansible cannot be installed on Microsoft windows machines. Ansible uses powershell remoting in windows machines. Though the Ansible uses linux for for running the ansible-playbooks, it uses "winrm" python module to talk to remote host machines.

#### Install Ansible on Linux Control Machine - RHEL/Centos/AmazonLinux using Python pip
* Install Ansible using pip
```
sudo pip install ansible
```
* Install **windows remote machine (winrm)**
```
sudo pip install "pywinrm>=0.22"
```

## Configuring Windows Server for Ansible
### Configuring WindowsRemoteMachine (winrm)
* Run as administrator and run the command **``` winrm quickconfig ```** at the command prompt
* check the winrm service configuration, the **winrm** authentication should be set to basic and the encypted traffic needs to be allowed through winrm
```
winrm get winrm/config/service
```
If the authentication is not basic and if encrypted traffic is not allowed, update the winrm config using the commands:

```
winrm set winrm/config/service/auth '@{Basic="true"}'
winrm set winrm/config/service/auth '@{AllowUnencrypted="true"}'
```
### Create Config and Inventory files

* Confirm that ansible is installed and Working
```
ansible --version
```
* create host file
```
vi inventory/hosts.yml
```
* Contents of the hosts.yml should be
```
[windows]
windows.hostname
```
* create variables folder the child file which contain the settings
```
mkdir inventory/group_vars
vi inventory/group_vars/windows.yml
```
* Contents of the windows.yml should be
```
ansible_ssh_user: administrator # A local user account on Windows environments
ansible_ssh_pass: password123 # The password for the Windows user
ansible_ssh_port: 5985
ansible_connection: winrm
#ansible_winrm_scheme: http
ansible_winrm_server_cert_validation: ignore
```

* The structure folder
```
inventories
  |__ group_vars
  |    |__ windows.yml
  |__ hosts.yml
```

## Connectivity to Windows Server
Try connecting to windows server
```
[user@ip-10-0-0-0 xyzuser]$ ansible windows -i inventories/hosts.yml  -m win_ping
10.0.0.0 | SUCCESS => {
    "changed": false,
    "failed": false,
    "ping": "pong"
}
```%