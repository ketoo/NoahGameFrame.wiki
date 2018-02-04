# 1 NoahGameFrame architecture intro

Many years ago, I working as a front-end developer, it's hard to find an architecture that with a good object/data management feature, this is the reason I want to write a frame and using it in my workplace.

During my career, I learned Ogre, Mygui, Bigworld, and Unity3D, and I got some ideas form these frame especially BigWorld and Ogre. Now NoahGameFrame can be used as a solution in gaming field with high performance.

In the bad old days, many people write a networking library as a back-end architecture, it's hard to maintain and expand new module because all codes working together and the coupling is too high. Today I’ll talk about a new architecture, which has a great help when developing your project, I hope this architecture can open a new door for those people who now working with a bad architecture.

All right, let us see the first solution in the bad old days...

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/11.png)

Well, the easiest solution is always best to consider first...

## The advantages:
Totally speaking, it's so simple and easy to understanding, your new team member may join your job quickly.

## The disadvantages:
It's hard for scaling, and when a game crash occurs, it can kick all players offline simultaneously.

Alright, we add a new feature for this: load balancing and Database agent, it looks like below:

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/22.jpg)

## The advantages:
The multiple processes can hold more business needs and avoid the single point.
The new network agent can protect the game server to avoid the hostile attack.
We can do not use multiple threads to hand the database business because the new DB Server, which can make the architecture cleaner.

## The disadvantages:
More complex than the first solution.
It's also hard for scaling.

Let us looks the third solution (NoahGameFrame):


![](https://github.com/ketoo/NoahGameFrame/blob/develop/Introduce/img/NF_server_arch.png)


## The advantages:
It's easy for scaling.
Supporting load balancing
Supproting plugin mode
Supproting interface oriented development
Avoid sigle point problem

## The disadvantages:
More complex than the other solutions.

### Some other features:

It clear to know from the archihtecture graph that the architecture includes Master Aerver, World Aerver, Game Aerver, Login Aerver and Proxy Server.

## Regarding to Master Server:

The Master server (NFMasterNet_ServerPlugin) holding all Wolrd Server peers and Login Server peers.


### OnWorldRegisteredProcess
The Master called the OnWorldRegisteredProcess function when a World Server registered to the Master Server

### OnRefreshWorldInfoProcess
The Master called the OnRefreshWorldInfoProcess function when a World Server reported the state to the Master Server

### OnLoginRegisteredProcess
The Master called the OnLoginRegisteredProcess function when a Login Server registered to the Master Server

### OnRefreshLoginInfoProcess
The Master called the OnLoginRegisteredProcess function when a Login Server reported the state to the Master Server

## Regarding to Login Server:

The Login Server (NFLoginNet_ServerPlugin) holding all client peers when the front-end first time connect to the back-end, once the front-end got the proxy infomation than discconnect from the Login Server.

### OnClientConnected
The Login Servers call the OnClientConnected operation once the clients are connected to the Login Server.

## ReagrRegardingding to World Server:

The World Server holding all Game Server peers and Proxy Server peers. Besides, the World Server response for reporting the Proxy State and Game State to the Master Server.

### OnProxyServerRegisteredProcess

### OnRefreshProxyServerInfoProcess

### OnGameServerRegisteredProcess

### OnRefreshGameServerInfoProcess

### ServerReport
The World Servers call the ServerReport operation when the Proxy Server or Game Server connected to the World Server or discconected.

### SynGameToProxy
The World Servers call the SynGameToProxy operation when the Proxy Server or Game Server connected to the World Server or discconected.

### Register
The World Servers call the Register operation once after they are connected to the Master Server.

## Regarding to plugin management and module management:

A plugin is a container which organise the modules, the class PluginManager manage all plugins and modules.
People who wants to add a module must use the Macro REGISTER_MODULE to create the instance for that module in Install function.


# 2 The plugins and modules of NoahGameFrame

# 3 Props management concept

# 4 The advances in data-driven design

# 5 The object management of NoahGameFrame

# 6 The data mapping of NoahGameFrame

# 7 Interface Oriented Design and Data Oriented Design