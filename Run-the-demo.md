- run this command on the host ```ubuntu1``` 
```
$ sudo -s
```

- To Display information about sensors, run this command on the host ```ubuntu1``` 
```
# salt vMX1 junos.cli "show agent sensors"
```
- Use the healthbot GUI to verify the devices health.  
If the devices were correctly configured, all BGP sessions should be established, and the devices health should be ```Good``` (green color).      

- To verify if SaltStack receives webhook notifications from Healthbot, run this command on the host ```ubuntu1```
```
# tcpdump -i eth0 port 5001 -vv
```
- Salt provides a runner that displays events in real-time as they are received.   
Run this command on the host ```ubuntu1``` to watch the 0MQ event bus: 
```
# salt-run state.event pretty=True
```
- Change the device health (as example, connect to a vmx router and do a configuration change to break a BGP session).  
Use healthbot GUI to verify the devices state. The state of its peer should become ```Risk``` (red color). 

- Verify the ticket details on the RT GUI.  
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

