# Configure Healthbot 

We will use Python to configure Healthbot 

## Install the requirements

on the host ```ubuntu```, run these commands:
```
$ sudo apt install python-minimal
$ sudo apt install python-pip
$ pip install requests
$ pip install pyyaml
```

## Configure Healthbot with Python 

[This python script](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/configure_healthbot.py) will configure Healthbot with:
- Rules using Openconfig to collect data from Junos
- A playbook 
- Webhook notifications to SaltStack (host ```ubuntu1```)   
- The devices ```vMX1``` to ```vMX7```
- A device group configured with:
    - The devices ```vMX1``` to ```vMX7```
    - The webhook notifications to SaltStack
    - An instance of the playbook 

on the host ```ubuntu```, run this command to configure healthbot: 
```
$ python ./configure_healthbot.py
```
# Healthbot GUI

Use the healthbot GUI to verify the devices health.  
If the devices were correctly configured, all BGP sessions should be established, and the devices health should be ```Good``` (green color).      

# Display information about sensors on Junos devices 
To Display information about sensors, run this command on the host ```ubuntu1``` 

```
$ sudo -s
```
```
# salt vMX1 junos.cli "show agent sensors"
```
# Watch webhook notifications sent by healthbot to SaltStack

To verify if SaltStack receives webhook notifications from Healthbot, run this command on the host ```ubuntu1```
```
# tcpdump -i eth0 port 5001 -vv
```
# Watch SaltStack Event bus

Salt provides a runner that displays events in real-time as they are received.   
Run this command on the host ```ubuntu1``` to watch the 0MQ event bus: 
```
# salt-run state.event pretty=True
```
# Trigger a webhook notification  

Change the device health (as example, connect to a vmx router and do a configuration change to break a BGP session).  
Use healthbot GUI to verify the devices state. The state of its peer should become ```Risk``` (red color).   
Healthbot will send a webhook notification to SaltStack.  

# RT GUI

Verify the ticket details on the RT GUI.  
You should see a ticket for the faulty device.  
Open the ticket, you should see these updates:  
- show commands output attached 
- the message configured in healthbot for this rule  

Each time the device health will change, the ticket will be updated.  

Tickets with a status ```open``` or ```new```: 

![tickets.png](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/resources/tickets.png)  

Ticket history:  

![history.png](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/resources/history.png)  

Files attached to a ticket:  

![attachments.png](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/resources/attachments.png)  

