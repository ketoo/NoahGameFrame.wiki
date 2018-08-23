# Hello world!

### How to compile the frame?

Have you read the readme on the main page? https://github.com/ketoo/NoahGameFrame

### How to run the hello world1?

1. Run the script **_Out\runtutorial.bat** or **_Out\runtutoriald.sh**  can start the tutorial demo

2. Open the file "_Out\runtutorial.bat" or "_Out\runtutoriald.sh" and change "Tutorial1.xml" as "Tutorial2.xml" then you can run the tutorial2.

**PS: if you want to run other tutorial2 plugins please Open the file "_Out\runtutorial.bat" or "_Out\runtutoriald.sh" and change "Tutorial1.xml" as "Tutorial2.xml".

### How to debug the hello world1 with VS?

Solution 1:

a. Set the project named "NFPluginLoader" as the startup project

b. Set the debugging command arguments as "Server=TutorialServer ID=0 Tutorial1.xml"

c. Set the debugging working directory as "$(SolutionDir)/\_Out/\$(Configuration)"

d. Run the project named "NFPluginLoader" in VS

Solution 2:

a. Open the properties of the project named "Tutorial1"

b. Set the debugging command arguments as "Server=TutorialServer ID=0 Tutorial1.xml"

c. Set the debugging working directory as "$(SolutionDir)/\_Out/\$(Configuration)"

d. Set the command as "$(SolutionDir)\_Out\Debug\NFPluginLoader_d.exe"

e. Run the project named "Tutorial1" in VS then you can debug the Tutorial1 plugin.

# Architecture
![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/NF_server_arch.png)

## Master Server
Regarding Master Server, the plugin named NFMasterNet_ServerPlugin holding all Wolrd Server peers and Login Server peers.

### Master: Handling Login Server Peers

#### OnLoginRegisteredProcess
The Master called the OnLoginRegisteredProcess function when a Login Server registered to the Master Server

#### OnRefreshLoginInfoProcess
The Master called the OnLoginRegisteredProcess function when a Login Server reported the state to the Master Server

### Master: Handling World Server Peers

#### OnWorldRegisteredProcess
The Master called the OnWorldRegisteredProcess function when a World Server registered to the Master Server

#### OnRefreshWorldInfoProcess
The Master called the OnRefreshWorldInfoProcess function when a World Server reported the state to the Master Server

## Login Server
The Login Server (NFLoginNet_ServerPlugin) holding all client peers when the front-end first time connect to the back-end, once the front-end got the proxy information then disconnect from the Login Server.

### Login: Handling Client Peers
#### OnClientConnected
The Login Servers call the OnClientConnected operation once the clients are connected to the Login Server.

## World Server
The World Server holding all Game Server peers and Proxy Server peers. Besides, the World Server response for reporting the Proxy-State and Game State to the Master Server.
### OnGameServerRegisteredProcess

### OnRefreshGameServerInfoProcess

```C++
NFCGameServerToWorldModule::ServerReport
```

The Game Servers call the ServerReport function when the Proxy Server or Game Server connected to the World Server or disconnected, this function describes how the game servers report their current workload to the World Server.

```C++
NFCWorldNet_ServerModule::SynGameToProxy
```

The World Servers call the SynGameToProxy function when the Proxy Server or Game Server connected to the World Server or disconnected, this function describes how the world servers report the game state to the Proxy Server.

### Register
The World Servers call the Register operation once after they are connected to the Master Server.

World: Handling Game Server Peers

World: Handling Proxy Server Peers
```C++
OnProxyServerRegisteredProcess
OnRefreshProxyServerInfoProcess
```

World: Reporting World states to the Master

## Game Server

### Game Server: Handling Proxy Peers
### Game Server: Reporting the Game States to the World

## Proxy Server

### Proxy Server: Handling Client Peers
### Proxy Server: Reporting Proxy States to the Master


# Load Balancing workflow

In the NoahGameFrame world, all proxy connect to the world sever and response for routing the net data between clients and game servers, below is the chart about this:

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/networking-balancing.png)


We can know from the sequence diagram that what the Proxy Server that the clients connected alway is the lowest load server, the means is when we add a new Proxy Server instance in run-time, the new instance is the lowest Proxy Server which will be provided to the clients.


# Scaling workflow

For the type of games like LOL and DOTA, the solution is:

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/workload_room.png)

# Plugin & Module management

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/NF_app_arch.png)

# Scene management

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/scene_group.png)

Swapping between two scenes:

Below the chart shows the flow about how to swap from the scene 1 (group 4) to the scene 2 (group 6):
![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/swap_scene.png)

NFObjects in the scene are divided into 3 parts: **Self Player(Self), Other Players(OP), Other Objects(OO)**. Clients will receive NFObjects data in 3 steps:
* Receive NFObject Id: ObjectEnterEvent, ObjectLeaveEvent
* Receive NFOBject Properties: PropertyEnterEvent
* Receive NFOBject Records: RecordEnterEvent

Below steps shows the data flow swapping from the scene 1 (group 4) to the scene 2 (group 6):
1. Stage 1 - **Self** leaves group 4 to group 0 (scene 1, group 4 -> scene 1, group 0)

* Tell **OP** : **Self** _id_ leaves.

* Tell **Self** : **OP** _id_ leaves.

* Tell **Self** : **OO** _id_ leaves.

2. Stage 2 - **Self** enter scene 2 (scene 1, group 0 -> scene 2, group 0)

* Tell **Self** : Property [SceneID] changed.

3. Stage 3 - **Self** enter group 6 from group 0 (scene 2, group 0 -> scene 2, group 6)

* Tell **OP** : **Self** _id_ enters.

* Tell **Self** : **OP** _id_ enters.

* Tell **Self** : **OO** _id_ enters.

* Tell **Self** : **OP** _properties_ enter. 

* Tell **Self** : **OP** _records_ enter.

* Tell **OP** : **Self** _properties_ enter.

* Tell **OP** : **Self** _records_ enter.

# Broadcast

# Compiling & deploy

# Networking

The networking of NoahGameFrame using TCP protocol to communicate between different server, addition, using Protocol-buf to help pack and unpack the TCP stream.

About the sticking of TCP stream:

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/tcp_stream.png)

### Http supportting

### Sync feature

Using HTTP and coroutine to support the sync feature, even though it's a sync function, it doesn't block the main thread!

### Async feature

Base on Libevent, you need to add a callback function when using the async HTTP feature.

# Data Persistence

# Configuration for business