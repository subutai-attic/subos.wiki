A **Subutai Social Agent** provides functions for low level operations on ***Resource Host***.

It's communicates with a **Management** server, executes required commands and controls LXC containers. 

##Initialization
First step in the Subutai Agent initialization is reading a config file to load required parameters.

After start the Subutai Agent generates required GPG-keys and SSL-certificates. If keys already generated the Agent starts using it.

When all parameters configured, It's starting to connect to the Management server. 

After initialization the Agent service starts required goroutines for following functions: 

 - Collecting a system performance metrics to store it in a time-series database - InfluxDB;
 - Monitoring connections to the Management server, and reconnect the Agent if required;  
 - Processing alert events to send required notifications to the Management server; 
 - Checking created SSH-tunnels and recreating new if old was broken;
 - Sending heartbeats to the Management server;

When all background services started initialization finished. And all these goroutines continue working almost independently.

##Connection to Subutai Management server
Interaction with a Management server is main aim for the Subutai Agent. 

Before getting requests from the Management server the Agent should be connected to it. After sending a connection request the resource host should be approved by a administrator of the peer. 

After initialization the Subutai Agent starts from checking if the Management server accessible. After this the Agent trying to verify if this Resource host already approved and ready to work: 

 1. If the Management server reachable and the Resource host already approved - the Agent starts normal operation;
 2. If the Management server reachable and the Resource host not added - the Agent sending a connection request;

The connection request to the Management server is JSON with following fields: 

 - ID;
 - Hostname;
 - Public GPG-key;
 - Public SSL-cert;
 - Secret;
 - List of network interfaces;
 - Host architecture; 
 - List of LXC containers;

The Agent will be sending the connection request until the Management server accept it with a required HTTP status. When request accepted, the Agent just need to perform checking until host will be approved, repeating it with some period.

If any of provided steps fails the Subutai Agent will continue reties until get a required response. 

The connection step required for security reasons to prevent adding disallowed hosts to peer. The connection request allows to exchange GPG-keys between the Subutai Agent and the Management server. 

After approving the Resource host all interconnections between the Management server and the Subutai Agent will be secured by Bi-directional SSL connection. 

The Subutai Agent tracks connection state to the Management server and reinitializing it if required. 

##Heartbeat

When the Subutai Agent initialized and connected to the Management server it starts sending heartbeats. 

Every 30 seconds the Subutai Agent checks if any new information can be transferred to the Management server. 

Every heartbeat is JSON with following fields: 

 - ID;
 - Type; 
 - Hostname;
 - Architecture; 
 - Instance type;
 - List of containers; 
 - List of network interfaces; 
 - List of active alerts; 

The Subutai Agent sends full heartbeat after each reconnect to Management server. After this it sends only heartbeats with changes, ignoring duplicates. 

Additional to checking every heartbeat changes every 30 seconds, the Subutai Agent force collecting new heartbeat after any action requested by the Management server. For example, if the Management server sends command to clone a container the Agent will send heartbeat immediately because of changes in system. 

Since requests from the Management server can be processed parallel there is additional limitation for reducing load: If the previous heartbeat was sent less then 5 seconds ago, new sending will be delayed for 5 second. It allows to keep load low and interact with the Management server very fast. 

We are planning to add sending only changes in heartbeat to prevent sending full heartbeat every time.

##Request/Response

The Subutai Agent listening special socket to getting commands immediately - `:7070`. 

The Management server uses this HTTP service to force the Agent receive new commands from queue. Following endpoints used here: 

 - /trigger - to force the Agent to get list of new commands;
 - /ping - to check if Agent alive;
 - /heartbeat - to force sending heartbeat. 

When the Management server trigger the Agent to get new commands, the Agent can get one or several commands if them accessible in queue. Received commands can be executed parallel, without waiting finishing of the rest. 

When the single command executed the Agent collecting stdout and stderr outputs, exit code of the command and sending it back to Management server as response. 

##Command execution
The Management server can set limited time for execution of the command. Execution of the command will be interrupted if time limitation reached. 

The command could be sent as `daemon` mode. In this case the command will be never interrupted. 

The commands can be executed on the Resource host or any of the it's containers. 

##Alerts
The Subutai Agent during all working cycle collecting information about the system and containers. 

Following parameters are used for monitoring: 

 - CPU load;
 - RAM usage;
 - Disk usage.

The Subutai Agent collect latest data in memory to optimize performance of the alert generation. Only containers with set threshold will be processed by alert system. 

If any alert information accessible it will be sent to Management server with next heartbeat. And until value larger than threshold alerts will keep sending.  

##Restore container state

When new containers cloned and started each container stores personal state in the special file. The Subutai Agent reading this state with some period and trying to restore the container state. 

So if s container was started, after system restart the Subutai Agent will start all containers that was active. Stopped container will continue keep in the stopped state.  

There is a special protection in the restore system. If one container broken the Subutai Agent tries to restore the state 5 times with some delay. If no success reached during this operation, the container will be marked as broken and restore operation will be stopped for it. 