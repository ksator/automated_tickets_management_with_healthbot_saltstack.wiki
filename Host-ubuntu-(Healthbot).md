On the host ```ubuntu``` we will install and configure Healthbot. 

Here are the instructions

# host details
```
$ lsb_release -a
```

# install Healthbot

Download and install Healthbot.  

# configure Healthbot with Python

## install the requirements

run these commands to install these python libraries
```
$ pip install requests
$ pip install pyyaml
```

## configure Healthbot 


[This python script](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/configure_healthbot.py) will configure Healthbot with:
- Topics and rules using Openconfig to collect data from Junos
- A playbook 
- Webhook notifications to SaltStack (host ```ubuntu1```)   
- The devices ```vMX1``` to ```vMX7```
- A devices group configured with:
    - The devices ```vMX1``` to ```vMX7```
    - The webhook notifications to SaltStack
    - An instance of the playbook 

Run this command to configure healthbot: 
```
$ python ./configure_healthbot.py
```
