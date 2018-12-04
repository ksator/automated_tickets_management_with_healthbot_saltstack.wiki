## Building blocks 

You will need: 
- Junos devices 
- One Ubuntu VM (16.04) with healthbot (1.0)
- One Ubuntu VM (16.04) with SaltStack and Request Tracker

## Management IP addresses 

Here are the management ip addresses I am using in my scripts.  
Update the scripts to use the management ip addresses of your lab.  
You can use less Junos devices if you want (you need at least 2 devices to test protocols).    

| Host        | Management IP address           |
| ------------- |:-------------:| 
| ubuntu        | 100.123.35.0 |
| ubuntu1        | 100.123.35.1 |
| vMX1      | 100.123.1.0 |
| vMX2      | 100.123.1.1   |
| vMX3      | 100.123.1.2   |
| vMX4      | 100.123.1.3   |
| vMX5      | 100.123.1.4   |
| vMX6      | 100.123.1.5   |
| vMX7      | 100.123.1.6   |

## Topology

You can use less Junos devices if you want (you need at least 2 devices to test protocols).  

![topology.png](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/resources/topology.png)  

## Junos details

### Junos version

This demo requires the packages Junos packages ```openconfig``` and ```network agent```  

```
jcluser@vMX1> show version | match openconfig
JUNOS Openconfig [0.0.0.10-1]
```
```
jcluser@vMX1> show version | match telemetry
JUNOS na telemetry [18.2R1.9-C1]
```

Starting with Junos OS Release 18.3R1: 
- the Junos OS image includes the ```OpenConfig``` package; therefore, you do not need anymore to install ```OpenConfig``` separately on your device.  
- the Junos OS image includes the ```Network Agent```, therefore, you do not need anymore to install the ```network agent``` separately on your device.  

This Openconfig telemetry setup is using an older Junos release, so it is required to install these packages.  
We will install them on Junos devices later on using SaltStack. 

### Junos configuration
```
jcluser@vMX-1> show configuration system services netconf | display set
set system services netconf ssh
```
Ths below configuration is required for Openconfig telemetry. This will be configured on all devices later on using SaltStack. 
```
jcluser@vMX-1> show configuration system services extension-service | display set
set system services extension-service request-response grpc clear-text port 32768
set system services extension-service request-response grpc skip-authentication
set system services extension-service notification allow-clients address 0.0.0.0/0

```
## Other components

Read the wiki to get instruction to install and configure the other components (Docker, SaltStack, python libraries, healthbot ...) 