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
Supporting plugin mode
Supporting interface oriented development
Avoid single point problem

## The disadvantages:
More complex than the other solutions.

### Some other features:

It clear to know from the architecture graph that the architecture includes Master Server, World Server, Game Server, Login Server and Proxy Server.

### Regarding Master Server:

The Master server (NFMasterNet_ServerPlugin) holding all Wolrd Server peers and Login Server peers.


### ReagrRegardingding to World Server:
The World Server holding all Game Server peers and Proxy Server peers. Besides, the World Server response for reporting the Proxy State and Game State to the Master Server.



# 2 The plugins and modules of NoahGameFrame

When I was learning Ogre frame, the first concept I learned is the plugin, everything is plugin in Ogre's world. The author of Ogre abstract the importance interface for Ogre frame, such as file management interface, render engine interface, and scene management interface. People can just implement that interface as a new plugin the replace the original plugin. For instance, people can use OpenGL plugin to replace D3D plugin in Ogre's world but do not need to restart the application.

In NoahGameFrame's world, a plugin is a container which organises the modules, the class NFPluginManager manage all plugins and modules.

### How to load the plugin?

In NoahGameFrame's world, all plugin's name will be saved in a file named "Plugin.xml" where the folds is _Out/NFDataCfg/Debug or _Out/NFDataCfg/Release.

Let us see the file's content:



### How to add a new plugin?


### How to add a new module?

People who want to add a module must use the Macro REGISTER_MODULE to create the instance for that module in Install function.



# 3 Props management concept

# 4 The advances in data-driven design

# 5 The object management of NoahGameFrame

# 6 The data mapping of NoahGameFrame

# 7 Interface Oriented Design and Data Oriented Design