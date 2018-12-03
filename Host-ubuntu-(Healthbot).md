On the host ```ubuntu``` we will install and configure Healthbot. 

Here are the instructions

# Install Healthbot

- Download Healthbot https://support.juniper.net/support/downloads/  
- Install Healthbot  

Here's the Healthbot documentation https://techlibrary.juniper.net/documentation/product/en_US/contrail-healthbot

 

# Configure Healthbot with Python

## Install the requirements

run these commands to install these python libraries
```
$ sudo apt install python-minimal
$ sudo apt install python-pip
$ pip install requests
$ pip install pyyaml
```

## Configure Healthbot 

[This python script](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/configure_healthbot.py) will configure Healthbot with:
- Rules using Openconfig to collect data from Junos
- A playbook 
- Webhook notifications to SaltStack (host ```ubuntu1```)   
- The devices ```vMX1``` to ```vMX7```
- A device group configured with:
    - The devices ```vMX1``` to ```vMX7```
    - The webhook notifications to SaltStack
    - An instance of the playbook 

Run this command to configure healthbot: 
```
$ python ./configure_healthbot.py
```
