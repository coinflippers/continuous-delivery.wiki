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

## Path to success  
on openstack create a key named “openstack”  
change out the information in the yaml file to match information in the openstack RC file  
make sure the local machine has ansible installed  
run:  
`ansible-playbook openstack_setup.yml -i environments/staging/inventory.yml`  
ssh into the mgmt machine using the openstack key created in step 1  
clone the repo into the home folder  
`https://github.com/coinflippers/continuous-delivery`  
run the next steps that creates the instances specific to our project from the repo just cloned  
`ansible-playbook openstack_compute.yml -i environments/staging/inventory.yml`  
Copy the key to mgmt machine into the .ssh folder and run
`ansible-playbook site.yml -i environments/staging/inventory.yml --private-key ~/.ssh/openstack.key`


