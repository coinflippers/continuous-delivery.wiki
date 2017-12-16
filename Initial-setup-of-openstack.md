FIX IN DOCS:
How to handle the key...  

## From localmachine  
...or whatever machine want to do the initial setup from, this machine won't used again unless we want to rebuild everything including the control machine that will be created within openstack

### On local machine install:  
* [Ansible](http://docs.ansible.com/ansible/latest/intro_installation.html#control-machine-requirements)
* [Openstack CLI](https://docs.openstack.org/mitaka/user-guide/common/cli_install_openstack_command_line_clients.html)



### Pull this repo  
And update the information in the openstack_setup.yml  
```- hosts: localhost
  vars:
    - auth_url: https://labcloudftk.lnu.se:5000
    - project: Group01_project
    - ansible: mgmt
    - network: coinflippers_lan
    - subnet: coinflippers_subnet
    - range: 192.168.10.0/24
    - router: coinflippers_router
    - key_name: coinflippers
```  

### From local machine run:  
`ansible-playbook openstack_setup.yml -i environments/staging/inventory.yml`  
enter username and password for openstack account  
