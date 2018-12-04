# Junos devices packages

This demo requires the packages Junos packages ```openconfig``` and ```network agent``` 

Starting with Junos OS Release 18.3R1, the Junos OS image includes the ```OpenConfig``` package; therefore, you do not need to install ```OpenConfig``` separately on your device.  
Starting with Junos OS Release 18.3R1, the Junos OS image includes the ```Network Agent```, therefore, you do not need to install the ```network agent``` separately on your device.  

This Openconfig telemetry setup is using an older Junos release, so it is required to install these packages.  

## download the packages

download them from juniper website and copy them on the host ```ubuntu1``` in the directory ```/home/jcluser/```

## load the packages to Junos devices

run these commands on the host ```ubuntu1``` 
```
$ sudo -s
```
```
# salt 'vMX*' junos.file_copy /home/jcluser/network-agent-x86-32-18.2R1-S3.2-C1.tgz network-agent-x86-32-18.2R1-S3.2-C1.tgz
```
```
# salt 'vMX*' junos.file_copy /home/jcluser/junos-openconfig-x86-32-0.0.0.10-1.tgz  junos-openconfig-x86-32-0.0.0.10-1.tgz
```
## Install the packages 

# Junos devices configuration

- run this command on the host ```ubuntu1``` 
```
$ sudo -s
```
Configure the network devices with grpc service  
The saltstack state file [extension_service.sls](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/states/extension_service.sls) uses the configuration file [extension_service.conf](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/states/extension_service.conf)  
Run this command on the host ```ubuntu1``` to configure grpc on vMX devices 
```
# salt 'vMX*' state.apply extension_service
```
```
# salt vMX1 junos.cli "show system commit"
# salt vMX1 junos.cli "show configuration | compare rollback 1"
```
Configure the network devices with BGP  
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
