run this command on the host ```ubuntu1``` 
```
$ sudo -s
```
To verify if SaltStack receives webhook notifications from Healthbot, run this command on the host ```ubuntu1```
```
# tcpdump -i eth0 port 5001 -vv
```
Salt provides a runner that displays events in real-time as they are received.  
Run this command on the host ```ubuntu1``` to watch the 0MQ event bus: 
```
# salt-run state.event pretty=True
```

Verify the ticket details on the RT GUI

