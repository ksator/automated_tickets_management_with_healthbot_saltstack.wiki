On the host ```ubuntu1```, we will: 
- install Docker
- Pull a Request Tracker Docker image
- Instantiate a Request Tracker Docker container 
- Install a python library that provides an easy programming interface for dealing with Request Tracker
- Install SaltStack 
- Configure SaltStack to manage tickets based on webhook notifications from Healthbot

Here are the detailed instructions 

# Docker 

Install Docker

```
$ sudo apt-get update
```
```
$ sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common
```
```
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
```
$ sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
```
```
$ sudo apt-get update
```
```
$ sudo apt-get install docker-ce
```
```
$ sudo docker run hello-world
```
```
$ sudo groupadd docker
```
```
$ sudo usermod -aG docker $USER
```

Exit the ssh session and open an new ssh session and run these commands to verify you installed Docker properly:  
```
$ docker run hello-world

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/engine/userguide/
```
```
$ docker --version
Docker version 18.03.1-ce, build 9ee9f40
```

# Request Tracker

Request Tracker (RT) is an open source issue tracking system.  
There is a Request Tracker Docker image available https://hub.docker.com/r/netsandbox/request-tracker/  

## Pull a Request Tracker Docker image

Pull the image:
```
$ docker pull netsandbox/request-tracker
```
Verify: 
```
$ docker images
REPOSITORY                   TAG                 IMAGE ID            CREATED             SIZE
netsandbox/request-tracker   latest              b3843a7d4744        4 months ago        423MB
```

## Instantiate a Request Tracker container 
```
$ docker run -d --rm --name rt -p 9081:80 netsandbox/request-tracker
```
Verify: 
```
$ docker ps
CONTAINER ID        IMAGE                        COMMAND                  CREATED             STATUS                  PORTS                                                 NAMES
0945209bfe14        netsandbox/request-tracker   "/usr/sbin/apache2 -…"   26 hours ago        Up 26 hours             0.0.0.0:9081->80/tcp                                  rt
```

## Verify you can access to RT GUI

Access RT GUI with ```http://100.123.35.1:9081``` in a browser.  
The default ```root``` user password is ```password```

## Install the ```rt``` python library 

This python library provides an easy programming interface for dealing with RT
```
$ sudo -s
```
```
# apt-get install python-pip
```
```
# pip install requests nose six rt
```
Verify
```
# pip list
```

## Verify you can use ```rt``` Python library
Python interactive session : 
```
# python
Python 2.7.12 (default, Dec  4 2017, 14:50:18)
[GCC 5.4.0 20160609] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import rt
>>> tracker = rt.Rt('http://100.123.35.1:9081/REST/1.0/', 'root', 'password')
>>> tracker.url
'http://100.123.35.1:9081/REST/1.0/'
>>> tracker.login()
True
>>> tracker.search(Queue='General', Status='new')
[]
>>> tracker.create_ticket(Queue='General', Subject='abc', Text='bla bla bla')
1
>>> tracker.reply(1, text='notes you want to add to the ticket 1')
True
>>> tracker.search(Queue='General')
[{u'Status': u'open', u'Priority': u'3', u'Resolved': u'Not set', u'TimeLeft': u'0', u'Creator': u'root', u'Started': u'Wed Jul 11 09:30:57 2018', u'Starts': u'Not set', u'Created': u'Wed Jul 11 09:30:10 2018', u'Due': u'Not set', u'LastUpdated': u'Wed Jul 11 09:30:57 2018', u'FinalPriority': u'0', u'Queue': u'General', 'Requestors': [u''], u'Owner': u'Nobody', u'Told': u'Not set', u'TimeEstimated': u'0', u'InitialPriority': u'0', u'id': u'ticket/1', u'TimeWorked': u'0', u'Subject': u'abc'}]
>>> for item in  tracker.search(Queue='General'):
...    print item['id']
...
ticket/1
>>> tracker.logout()
True
>>> exit()
```

Use RT GUI to verify the ticket details you created previously with Python interactive session

# SaltStack

We will install and configure SaltStack.  
In this demo, all SaltStack components are running on the same ubuntu host. So, using a SaltStack minion is optional. We can run proxy as daemon on the master.   

## SaltStack master 

### install SaltStack master

```
# wget -O - https://repo.saltstack.com/apt/ubuntu/16.04/amd64/archive/2018.3.2/SALTSTACK-GPG-KEY.pub | sudo apt-key add -
```
Add ```deb http://repo.saltstack.com/apt/ubuntu/16.04/amd64/archive/2018.3.2 xenial main``` in the file ```/etc/apt/sources.list.d/saltstack.list```
```
# touch /etc/apt/sources.list.d/saltstack.list
```
```
# nano /etc/apt/sources.list.d/saltstack.list
```
```
# more /etc/apt/sources.list.d/saltstack.list
deb http://repo.saltstack.com/apt/ubuntu/16.04/amd64/archive/2018.3.2 xenial main
```
```
# sudo apt-get update
```
```
# sudo apt-get install salt-master
```
Verify you installed properly SaltStack master
```
# salt --version
salt 2018.3.2 (Oxygen)
```
```
# salt-master --version
salt-master 2018.3.2 (Oxygen)
```
Show program's dependencies and version number

```
# salt --versions-report
```

### Configure SaltStack master

copy this [SaltStack master configuration file](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/master) in the file ```/etc/salt/master```
```
# cp master /etc/salt/master
```

### Restart the salt-master service

Use this command to restart the salt-master service
```
# service salt-master restart
```

### Verify the salt-master status

To see the Salt processes: 
```
# ps -ef | grep salt
```
To check the status, you can run these commands: 
```
# systemctl status salt-master.service
```
```
# service salt-master status
```

### SaltStack master log

```
# more /var/log/salt/master 
```
```
# tail -f /var/log/salt/master
```

## SaltStack minion (optional)  

In this demo, all SaltStack components are running on the same ubuntu host. So, using a SaltStack minion is optional. We can run proxy as daemon on the master.   

### Install SaltStack minion 

```
# sudo apt-get install salt-minion
```
Verify if salt-minion was installed properly
```
# salt-minion --version
salt-minion 2018.3.2 (Oxygen)
```

### Configure SaltStack minion 

On the minion, copy this [minion configuration file](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/minion) in the file ```/etc/salt/minion```
```
# cp minion /etc/salt/minion
```
### Restart the salt-minion service

Use this command to restart the salt-minion service
```
# service salt-minion restart
```

### Verify the salt-minion status

To see the Salt processes: 
```
# ps -ef | grep salt
```
To check the status: 
```
# systemctl status salt-minion.service
```
```
# service salt-minion status
```

### Verify the keys

By default, you need to accept the minions/proxies public keys on the master.   

To list all public keys:
```
# salt-key -L
```
To accept a specified public key:
```
# salt-key -a minion1 -y
```
Or, to accept all pending keys:
```
# salt-key -A -y
```
We changed the [master configuration file](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/master) to auto accept the keys.  
So the keys are automatically accepted: 
```
# salt-key -L
```

### Verify master <-> minion communication 
```
# salt minion1 test.ping
```
```
# salt "minion1" cmd.run "pwd"
```

## Pillars

Pillars are variables.    
They are defined in sls files, with a yaml data structure.  
There is a ```top``` file.  
```top.sls``` file map minions and proxies to sls (pillars) files.  

### Pillars configuration

Refer to the [master configuration file](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/master) to know the location for pillars.  

create the directory ```/srv/pillar```
```
# mkdir /srv/pillar
```
copy [these files](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/pillars) to the directory ```/srv/pillar``` 

```
# cp pillars/* /srv/pillar/.
```

### Pillars configuration verification

```
# salt-run pillar.show_pillar vMX1
```
```
# salt-run pillar.show_pillar
```

## SaltStack Proxy

In this demo, all SaltStack components are running on the same ubuntu host.  
We will run proxy as daemon on the master.   

### Install requirements for SaltStack Junos proxy

```
# apt-get install python-pip
# pip list
# apt-get --auto-remove --yes remove python-openssl
# pip install pyOpenSSL junos-eznc jxmlease jsnapy
# pip list
```

### Verify you can use junos-eznc
```
# python
Python 2.7.12 (default, Dec  4 2017, 14:50:18)
[GCC 5.4.0 20160609] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> from jnpr.junos import Device
>>> dev=Device(host='100.123.1.1', user="jcluser", password="Juniper!1")
>>> dev.open()
Device(100.123.1.1)
>>> dev.facts['version']
'17.4R1-S2.2'
>>> dev.close()
>>> exit()
```
### Configure the SaltStack proxy 

copy the [proxy configuration file](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/proxy) in the file ```/etc/salt/proxy```  

```
# cp proxy /etc/salt/proxy
```
### Start SaltStack proxies 

You need one salt proxy process per device.
to start the proxy as a daemon for each device, run these commands:
```
# sudo salt-proxy -d --proxyid=vMX1
# sudo salt-proxy -d --proxyid=vMX2
# sudo salt-proxy -d --proxyid=vMX3
# sudo salt-proxy -d --proxyid=vMX4
# sudo salt-proxy -d --proxyid=vMX5
# sudo salt-proxy -d --proxyid=vMX6
# sudo salt-proxy -d --proxyid=vMX7
```
you can run this command to start it with a debug log level: 
```
# sudo salt-proxy -l debug --proxyid=vMX1
```
To see the SaltStack processes, run this command: 
```
# ps -ef | grep salt
```

### Verify the keys 

By default, you need to accept the minions/proxies public keys on the master.   
We changed the [master configuration file](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/master) to auto accept the keys.  
So the keys are automatically accepted: 
```
# salt-key -L
```

### Verify master <-> proxies communication

On the master: 
```
# salt 'vMX*' test.ping
```
```
# salt 'vMX*' junos.cli "show version"
```

## SaltStack file server

Salt runs a file server to deliver files to minions and proxies.  
The file server has SaltStack state files.  
The [master configuration file](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/master) indicates the location for the file servers.  

### SaltStack state files

Salt establishes a client-server model to bring infrastructure components in line with a given policy (salt state modules, in salt state sls files).  
create the directory ```/srv/salt```
```
# mkdir /srv/salt
```
copy these [states files](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/states) in the directory ```/srv/salt```

## SaltStack reactor

### map some events to reactor sls files

To map some events to reactor sls files, on the master, copy the [reactor configuration file](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/reactor.conf) to ```/etc/salt/master.d/reactor.conf```  
```
# cp reactor.conf /etc/salt/master.d/reactor.conf
```
Restart the salt master service:
```
# service salt-master restart
```
Verify the reactor operational state: 
```
# salt-run reactor.list
```
### add your reactor sls files to the master
create a ```/srv/reactor/``` directory    
```
# mkdir /srv/reactor/
```
and copy [these sls reactor files](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/reactors) to the directory ```/srv/reactor/```
```
# cp reactors/* /srv/reactor/.
```

## SaltStack Runners

### configure the runners

The runner directory is indicated in the [master configuration file](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/master)  

create the directory ```/srv/runners/```
```
# mkdir /srv/runners
```
and add [the files](https://github.com/ksator/automated_tickets_management_with_healthbot_saltstack/blob/master/runners) to the directory ```/srv/runners/```
```
# cp runners/* /srv/runners/.
```

### Test your runners 
```
# salt-run request_tracker.create_ticket subject='test subject' text='test text'
```
Verify using The RT GUI. Access RT GUI with ```http://100.123.35.1:9081``` in a browser. The default ```root``` user password is ```password```  
```
# salt-run request_tracker.change_ticket_status_to_resolved ticket_id=2
```
