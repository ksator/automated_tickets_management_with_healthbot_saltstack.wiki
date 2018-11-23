On the host ```ubuntu``` we will install and configure Healthbot. 

Here are the instructions

# host details
```
$ lsb_release -a
```

# install Healthbot

Download and install Healthbot.  
These instructions are not covered.   

# configure Healthbot 

## install the requirements

run these commands to install these python libraries
```
$ pip install requests
$ pip install pyyaml
```

## configure Healthbot 

Run this command to configure healthbot.  

This will configure Healthbot with:
- The devices vMX1 to vMX7
- Topics and rules using Openconfig to collect data from Junos
- A playbook 
- Web hook notifications to SaltStack (host ```ubuntu1```)   
- A devices group (including playbook instances)

```
$ python ./configure_healthbot.py
```
