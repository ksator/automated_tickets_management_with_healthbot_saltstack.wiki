- run this command on the host ```ubuntu1``` 
```
$ sudo -s
```
- Configure the network devices with grpc service  
The saltstack state file [extension_service.sls](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/states/extension_service.sls) uses the configuration file [extension_service.conf](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/states/extension_service.conf)  
Run this command on the host ```ubuntu1``` to configure grpc on vMX devices 
```
# salt 'vMX*' state.apply extension_service
```
```
# salt vMX1 junos.cli "show system commit"
# salt vMX1 junos.cli "show configuration | compare rollback 1"
```
- Configure the network devices with BGP  
The file [bgp.sls](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/states/bgp.sls) renders the template [bgp.conf](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/states/bgp.conf) using the vMX [pillars](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/pillars) and load the generated configuration to the vMX devices.  
Run this command on the host ```ubuntu1``` to configure BGP on vMX devices 
```
# salt 'vMX*' state.apply bgp
```
```
# salt vMX1 junos.cli "show system commit"
# salt vMX1 junos.cli "show configuration | compare rollback 1"
# salt vMX1 junos.cli "show bgp neighbor"
# salt vMX1 junos.cli 'show route protocol bgp'
```
