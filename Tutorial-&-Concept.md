# 1 NoahGameFrame architecture intro

Many years ago, I worked as a front-end developer. It was hard to find an architecture with a good object/data management feature, so I decided to write a framework to use at my workplace.

During my career, I learned Ogre, Mygui, Bigworld, and Unity3D, which gave me some ideas I could use in my own engine, especially BigWorld and Ogre. Eventually I created NoahGameFrame, my own engine which can be used as a high performance multiplayer gaming solution.

In the bad old days, many people had to write their own networking libraries and back-end architecture. It was hard to maintain, and hard to add new modules because all code had to work together and interface with the many internal parts. Today I’ll talk about a new architecture, which can be a great help when developing your project. I hope this new architecture can open a new door for anyone who is still working with a bad, hard to maintain architecture.

All right, let's see the first solution used in the bad old days...

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/11.png)

Well, it's always best to consider the easiest solution first...

## The advantages:
Technically speaking, it's so simple and easy to understand, new team members will find it easy to pick up and join in quickly.

## The disadvantages:
It's bad for scaling, and when a game crash occurs, it will kick all players offline simultaneously.

All right, we can add some new features to solve this: load balancing and server to interface with the Database for us. Our new design is pictured below:

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/22.jpg)

## The advantages:
Having gateways/multiple processes allows it to scale a little better, while also avoiding a single point of failure.

The GateServer can shield the GameServer from illegal external data, preventing hostile attacks and ensuring safety.

Having the DBServer gateway means we don't have to directly connect to the database, which will increase processing speed.

## The disadvantages:
More complex than the first solution, and we'll have to write some logic for asynchronous database accessing.
Still not ideal for scaling.

...Let's looks the third and final solution (the one NoahGameFrame uses):


![](https://github.com/ketoo/NoahGameFrame/blob/develop/Introduce/img/NF_server_arch.png)


## The advantages:
Great for scaling. Uses a multi-thread/process Actor model which can be dynamically expanded while maintaining a proportional response to the traffic load. Theoretically, by continuously expanding the hardware, the upper limit of the load can also be continuously increased.

Supports load balancing. Clients can be directed to connect to the server with the current lowest traffic load to distribute processing among a cluster of machines.

Supports a plugin architecture. Instead of maintaining a monolithic system, a large number of basic library plugins can used to increase development efficiency and simplicity.

Avoids the problem of having a single point of failure. Various functions are split into separate servers, effectively lowering the risk of having any single point of failure. A problem in one server won't bring down the entire cluster.

## The disadvantages:
More complex than both previously shown solutions.

### Some other features:

From the diagram, it's clear that the architecture includes Master Server, World Server, Game Server, Login Server and Proxy Server.

### Master Server:

The Master server (NFMasterNet_ServerPlugin) holds all World Server peers and Login Server peers.


### World Server:
The World Server holds all Game Server peers and Proxy Server peers. In addition, the World Server response for reporting the Proxy-State and Game State to the Master Server.



# 2 The plugins and modules of NoahGameFrame

When I was learning Ogre frame, the first concept I learned is the plugin, everything is the plugin in Ogre's world. The author of Ogre abstract the importance interface for Ogre frame, such as file management interface, render engine interface, and scene management interface. People can just implement that interface as a new plugin the replace the original plugin. For instance, people can use OpenGL plugin to replace D3D plugin in Ogre's world but do not need to restart the application.

In NoahGameFrame's world, a plugin is a container which organizes the modules, the class NFPluginManager manage all plugins and modules.

### How to load the plugin?

In NoahGameFrame's world, all plugin's name will be saved in a file named "Plugin.XML" where locating at _Out/NFDataCfg/Debug or _Out/NFDataCfg/Release.

Let us see the example:


```XML
<XML>
    <GameServer>
        <Plugin Name="NFKernelPlugin" />
        <Plugin Name="NFConfigPlugin" />
        <Plugin Name="NFGameServerPlugin" />
        <Plugin Name="NFGameServerNet_ServerPlugin" />
        <Plugin Name="NFGameServerNet_ClientPlugin" />
        <Plugin Name="NFLogPlugin" />
        <ConfigPath Name="../" />		
    </GameServer>
</XML>
```

When we start the application with the args "-d Server=GameServer ID=3", the application will load the plugins from the GameServer section that show above. In this example there have 6 plugins: NFKernelPlugin, NFConfigPlugin, NFGameServerPlugin, NFGameServerNet_ServerPlugin, NFGameServerNet_ClientPlugin and NFLogPlugin.

The arg "-d" means the application running with daemon mode (Only supporting Linux/mac/Unix), the arg "ID=3" means the applications' ID as 3.

So, who will load those plugins?

Absolutely is class NFCPluginManager. The class NFCPluginManager is a single mode class in the application.
When the application started, the class NFCPluginManager will be created and start to load the file "Plugin.xml" to load all plugins.

Below are the code:

```C++
int main(int argc, char* argv[])
{
    ProcessParameter(argc, argv);

    NFCPluginManager::GetSingletonPtr()->Awake();
    NFCPluginManager::GetSingletonPtr()->Init();
    NFCPluginManager::GetSingletonPtr()->AfterInit();
    NFCPluginManager::GetSingletonPtr()->CheckConfig();
    NFCPluginManager::GetSingletonPtr()->ReadyExecute();

    while (true)
    {
        std::this_thread::sleep_for(std::chrono::milliseconds(1));
        NFCPluginManager::GetSingletonPtr()->Execute();
    }

    NFCPluginManager::GetSingletonPtr()->BeforeShut();
    NFCPluginManager::GetSingletonPtr()->Shut();

    NFCPluginManager::GetSingletonPtr()->ReleaseInstance();

    return 0;
}
```


The function LoadPluginConfig will be called in function NFCPluginManager::Awake(), the function LoadPluginConfig response for loading and parsing the XML file. After that, the class NFCPluginManager will create a plugin instance for each plugin.

### How to add a new plugin and a new module? 

In Linux(Mac), a plugin is a .so file, but in windows, it is a .dll file.
If we want to create a new plugin in NoahGameFrame's world, we would copy the project from Tutorial1, it's the best easiest way to create a new plugin.

We can know from the Tutorial1 that the simplest plugin includes three classes, the one is a class inheritance NFIModule and the other two are the classes that inherit the class NFIplugin.

The codes are below:

```C++
class Tutorial1 : public NFIPlugin
{
public:
    Tutorial1(NFIPluginManager* p);

    virtual const int GetPluginVersion();

    virtual const std::string GetPluginName();

    virtual void Install()
    {
        REGISTER_MODULE(pPluginManager, NFIHelloWorld1, NFCHelloWorld1);
    }

    virtual void Uninstall();
};

NFIHelloWorld1: public NFIModule
{

};

class NFCHelloWorld1 : public NFIHelloWorld1
{
public:
    NFCHelloWorld1(NFIPluginManager* p);

    virtual bool Init();
    virtual bool AfterInit();

    virtual bool Execute();

    virtual bool BeforeShut();
    virtual bool Shut();

protected:

};
```

People who want to create an instance for one module, it's better to use the Macro REGISTER_MODULE to do this.
By the way, if we want to use the other module we can find a module by their interface class's name, such as:

```C++
NFCHelloWorld1::AfterInit()
{
    m_pKernelModule = pPluginManager->FindModule<NFIKernelModule>();
    m_pHelloWorld1 = pPluginManager->FindModule<NFIHelloWorld1>();
};
```

# 3 The concept of logic class and props management

In the old dark days, the programmer must write all the business classes by hand, for example:

If the business requirements need a dog, then we do these below:

```C++
class Dog
{
    int nDogID;
    std::string strDogName;
};
```



One day, the designers have a new idea, our dogs need HP and MP! Then we do these below:

```C++
class Dog
{
    int nDogID;
    int nMaxHP;
    int nHP;
    int nMaxMP;
    int nMP;

    std::string strDogName;

    std::list<DogFriend> lDogFriendList;
};
```

Another day the designer said: our dogs need friends! Then we do these below:


```C++
class DogFriend
{
    int nDogID;
    std::string strDogName;
};

class Dog
{
    int nDogID;
    int nMaxHP;
    int nHP;
    int nMaxMP;
    int nMP;

    std::string strDogName;

    std::list<DogFriend> lDogFriendList;
};
```

It's a hard time for developer especially when the needs change again and again.

Today, I'd like to talk about the new concept: logic classes!

Don't write any code for your business model like above! Don't write any code for saving them to the database! Don't write any code for broadcasting their props to others! It's logic classes! Following, we will have a magical journey in NoahGameFrame's world, hold onto your seats!


General speaking, all business classes are logic classes in NoahGameFrame's world because a class named NFIProperty/NFCProperty can support any kind of prop.
Now I show the example below:

```C++
class NFIProperty
{
    int64 GetInt();
    float GetFloat();
    string GetString();
    GUID GetObject();

    void SetInt(Int64 value);
    void SetFloat(float value);
    void  SetString(string value);
    void SetObject(GUIDvalue);
};

class Dog
{
    NFIProperty DogID;
    NFIProperty MaxHP;
    NFIProperty HP;
    NFIProperty MaxMP;
    NFIProperty MP;

    NFIProperty DogName;
};
```

After that, we use a PropertyManager to manage this props, below is the code:

```C++
class NFPropertyManager
{
    bool AddProp(const std::string& strPropName);
    NFIProperty GetProp(const std::string& strPropName);

    std::map<std::string, NFIProperty>
};

class Dog
{
    Dog()
    {
        mPropertyManager.AddProp(DogID);
        mPropertyManager.AddProp(MaxHP);
        mPropertyManager.AddProp(HP);
        mPropertyManager.AddProp(MaxMP);
        mPropertyManager.AddProp(MP);
        mPropertyManager.AddProp(DogName);
    }

    NFPropertyManager mPropertyManager;
};
```

By now we can clear to know that it's a great way to configure these props with a JSON file or XML file rather than call the function "NFPropertyManager::AddProp" in the constructor when creating an object.

So, the next step is to design a module for loading that XML file and call the function "NFPropertyManager::AddProp" automatically when creating an object.

First of all, the XML file describes below:

```XML
<?xml version='1.0' encoding='utf-8' ?>
<XML>
    <Propertys>
        <Property Id="DogID" Cache="0" Desc="Dog's ID" Force="0" Private="0" Public="0" Ref="0" Save="0" Type="string" Upload="0" />
        <Property Id="MaxHP" Cache="0" Desc="Dog's MaxHP" Force="0" Private="0" Public="0" Ref="0" Save="0" Type="string" Upload="0" />
        <Property Id="HP" Cache="0" Desc="Dog's HP" Force="0" Private="0" Public="0" Ref="0" Save="0" Type="int" Upload="0" />
        <Property Id="MaxMP" Cache="0" Desc="Dog's MaxMP" Force="0" Private="0" Public="0" Ref="0" Save="0" Type="int" Upload="0" />
        <Property Id="MP" Cache="0" Desc="Dog's MP" Force="0" Private="0" Public="0" Ref="0" Save="0" Type="int" Upload="0" />
        <Property Id="DogName" Cache="0" Desc="Dog's Name" Force="0" Private="0" Public="0" Ref="0" Save="0" Type="int" Upload="0" />
    </Propertys>
</XML>
```


What means of these fields?

* Id: The prop's name, for example, DogName and HP.
* Cache: Ture: save the prop into Redis
* Desc: Just a description for this prop, let designer easy to remember what mean of this prop.
* Force:
* Private: Ture: send the data to the client when the data changed.
* Public: Ture: send the data to the clients who around the object (in the view area) when the data changed.
* Ref: Ture: ref to another data (please set it as false before you know NF deeply)
* Save: Ture: save the prop to Mysql or other databases.
* Type: The type of this prop, such as int, float, string, object, vector2, vector3, 
* Upload: Allowing the client to upload the data to back-end and override the back-end's data.

We can know from the XML file that we can add all the props we need in the XML file and load them create the different object with different props.

By now, we can add any kind of props as we need and don't write any code for these under NoahGameFrame, this mode I called virtual logic class.


# 4 The data-driven programming

The data-driven development likes the test-driven development 

Test-driven development means we would design the interface for tester and design the testing case, after that the developer implement the interface. The same is true for developing that we would design the product's data first.

General speaking, data and driven mode are the two parts of data-driven development, in this section, I'd like to talk about the driven mode that base on the virtual logic class (data).

In traditional gaming programming, the workflow is:

Analyzing the business -> designing dynamic business struct -> designing static configuration struct by developer -> coding (loading configuration file and implement the needs) -> release version

In NoahGameFrame, the workflow is:

Analyzing the business (using excel generate the configuration/data struct automatically) -> designing business interface -> coding (just implement the needs) -> release version

We can clear to know from the workflow that it can generate the configuration/data struct automatically when the developer analyzing the business with the designer, it's the way to design the logic class.

After we have the logic class struct, then we can add an observer for these classes, below are the examples:


```C++
class NFIProperty
{
    int64 GetInt();
    float GetFloat();
    string GetString();
    GUID GetObject();

    void SetInt(Int64 value);
    void SetFloat(float value);
    void SetString(string value);
    void SetObject(GUIDvalue);

    //adding a call back handler (observer)
    void RegisterCallback(PROPERTY_EVENT_FUNCTOR_PTR cb);

    //call all handler point when event happended
    int OnEventHandler(NFIDataList::TData oldVar, NFIDataList::TData newVar);

    //the handler list
    vector<PROPERTY_EVENT_FUNCTOR_PTR> mtPropertyCallback;
};
```

First of all, we would register a handler into the property:

```
void NFCProperty::RegisterCallback(const PROPERTY_EVENT_FUNCTOR_PTR& cb)
{
    mtPropertyCallback.push_back(cb);
}
```

Then we change the value of this property, it will trigger the event handler automatically.

```
bool NFCProperty::SetInt(const NFINT64 value)
{
    if (eType != TDATA_INT)
    {
        return false;
    }

    if (value == GetInt())
    {
        return false;
    }

    NFCDataList::TData oldValue;
    oldValue = GetInt();

    mxData->SetInt(value);

    //trigger
    OnEventHandler(oldValue, value);

    return true;
}
```

Finnally the trigger working:

```
int NFCProperty::OnEventHandler(const NFIDataList::TData& oldVar, const NFIDataList::TData& newVar)
{
    if (mtPropertyCallback.size() <= 0)
    {
        return 0;
    }

    TPROPERTYCALLBACKEX::iterator it = mtPropertyCallback.begin();
    TPROPERTYCALLBACKEX::iterator end = mtPropertyCallback.end();
    for (it; it != end; ++it)
    {
        
        PROPERTY_EVENT_FUNCTOR_PTR& pFunPtr = *it;
        PROPERTY_EVENT_FUNCTOR* pFunc = pFunPtr.get();

        pFunc->operator()(mSelf, msPropertyName, oldVar, newVar);
    }

    return 0;
}
```

Yes, it's an observer pattern!

The class NFDataList::TData it is the same mean as the object of java/c#.

By now we can know that when we change the data then the observer will call the callback function which we register! So we can monitor the value of the props and add logic function. For example, we want to add some items for some players when the level is changed, we just need to register a function as the callback function of the property named "Level", then we can add items for that players. it's easy to divide a big function into several small functions to reduce the coupling.

The workflow of data-driven as below:
![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/NF_Event_driver.png)




# 5 The object management of NoahGameFrame

All we are know that everything is an object.

In the NoahGameFrame world, everything is an NFCObject/NFIObject, this object can include any props and can be used as an object such as NPC, monster, item or player, therefore you don't need to design your business class/struct such as the dog, cat and so on, sometimes we can compare the NFIObject to the model of MVC.

By the way, all objects must exist in a group unit, actually, the players create a room just creating a new group.

A scene unit likes a high building with many stories, and a group unit likes one floor of this building, more remarkable, all groups in one scene have the same data but the objects (NPC, monster, player).

When the application starts, the scene management will create one group (group 0, nonremovable) as the base group for each scene, all players who want to switch to the scene must switch to the base group first, then switch to the goal group (maybe allocate a new group every time). Correspondently, when a player want to leave from one scene, the player must switch to the base group from its group, then switch the scene.

The graph about the relationship between the group and the scene is below:

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/scene_group.png)

The object management of class NFIObject is class NFIKernelModule which have provide many interfaces for operating the object, such as:

```
    virtual bool ExistObject(const NFGUID& ident);
    virtual bool ExistObject(const NFGUID& ident, const int nSceneID, const int nGroupID);

    virtual NF_SHARE_PTR<NFIObject> GetObject(const NFGUID& ident);
    virtual NF_SHARE_PTR<NFIObject> CreateObject(const NFGUID& self, const int nSceneID, const int nGroupID, const std::string& strClassName, const std::string& strConfigIndex, const NFDataList& arg);

    virtual bool DestroyAll();
    virtual bool DestroySelf(const NFGUID& self);
    virtual bool DestroyObject(const NFGUID& self);

    virtual bool FindProperty(const NFGUID& self, const std::string& strPropertyName);

    virtual bool SetPropertyInt(const NFGUID& self, const std::string& strPropertyName, const NFINT64 nValue);
    virtual bool SetPropertyFloat(const NFGUID& self, const std::string& strPropertyName, const double dValue);
    virtual bool SetPropertyString(const NFGUID& self, const std::string& strPropertyName, const std::string& strValue);
    virtual bool SetPropertyObject(const NFGUID& self, const std::string& strPropertyName, const NFGUID& objectValue);
    virtual bool SetPropertyVector2(const NFGUID& self, const std::string& strPropertyName, const NFVector2& value);
    virtual bool SetPropertyVector3(const NFGUID& self, const std::string& strPropertyName, const NFVector3& value);

    virtual NFINT64 GetPropertyInt(const NFGUID& self, const std::string& strPropertyName);
    virtual int GetPropertyInt32(const NFGUID& self, const std::string& strPropertyName);	//equal to (int)GetPropertyInt(...), to remove C4244 warning
    virtual double GetPropertyFloat(const NFGUID& self, const std::string& strPropertyName);
    virtual const std::string& GetPropertyString(const NFGUID& self, const std::string& strPropertyName);
    virtual const NFGUID& GetPropertyObject(const NFGUID& self, const std::string& strPropertyName);
    virtual const NFVector2& GetPropertyVector2(const NFGUID& self, const std::string& strPropertyName);
    virtual const NFVector3& GetPropertyVector3(const NFGUID& self, const std::string& strPropertyName);
```

The sequence diagram of creating the instance for the logic class is below:

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/createobject.png)

# 6 The data mapping of NoahGameFrame

In the NoahGameFrame world, we have an advanced data mapping system which relates to the logic class. Do you remember these fields of the property system?

* Id: The prop's name, for example, DogName and HP.
* Cache: Ture: save the prop into Redis
* Desc: Just a description for this prop, let designer easy to remember what mean of this prop.
* Force:
* Private: Ture: send the data to the client when the data changed.
* Public: Ture: send the data to the clients who he can see when the data changed.
* Ref: Ture: ref to another data (please set it as false before you know NF deeply)
* Save: Ture: save the prop to Mysql or other databases.
* Type: The type of this prop, such as int, float, string, object, vector2, vector3, 
* Upload: Allowing the client to upload the data to back-end and override the back-end's data. 

Yes, how we data mapping dependence these fields especial the fields **Type**, **Private** and **Public**.

Normally, all complex data struct come from the base data type such as int, float(double), string, vector2, and vector3. Of course, we added a class name NFGUID in NoahGameFrame as the object's identity.

So, we just support six types data as below:

```
////////////////////////BaseCommon/////////////////////////////
message PropertyInt//The base protocol can not be transfer directly
{ 
    required bytes     property_name = 1;
    required int64      data = 2;
}

message PropertyFloat//The base protocol cannot be transfer directly
{ 
    required bytes     property_name = 1;
    required float      data = 2;
}

message PropertyString//The base protocol cannot be transfer directly
{ 
    required bytes     property_name = 1;
    required bytes     data = 2;
}

message PropertyObject//The base protocol cannot be transfer directly
{ 
    required bytes     property_name = 1;
    required Ident      data = 2;
}

message PropertyVector2//The base protocol cannot be transfer directly
{ 
    required bytes     property_name = 1;
    required Vector2      data = 2;
}

message PropertyVector3//The base protocol cannot be transfer directly
{ 
    required bytes     property_name = 1;
    required Vector3      data = 2;
}

//////////////////

message ObjectPropertyInt
{
    required Ident  player_id = 1;
    repeated PropertyInt	property_list = 2;
} 

message ObjectPropertyFloat
{
    required Ident player_id = 1;
    repeated PropertyFloat property_list = 2;
} 

message ObjectPropertyString
{
    required Ident player_id = 1;
    repeated PropertyString property_list = 2;
} 

message ObjectPropertyObject
{
    required Ident player_id = 1;
    repeated PropertyObject property_list = 2;
}

message ObjectPropertyVector2
{
    required Ident player_id = 1;
    repeated PropertyVector2 property_list = 2;
}

message ObjectPropertyVector3
{
    required Ident player_id = 1;
    repeated PropertyVector3 property_list = 2;
}
```

Now we have the data struct designed by Protocol-buf, if we want to send some message we can send these structs to the clients. For example, we want to send the "Level" information to the client, below is the pseudocode:

1. We would add the monitor/observer for the property named "Level"

```C++
bool NFCHelloWorld2::AfterInit()
{
     NFIObject* pObject = new NFCObject(NFGUID(0, 1), pPluginManager);

    //add a property for this object, actually, this step will be done automatically by NoahGaneFrame
    pObject->GetPropertyManager()->AddProperty(pObject->Self(), "Level", TDATA_INT);
   
    //add a callback function for "Level" property
    pObject->AddPropertyCallBack("Level", this, &NFCHelloWorld2::OnPropertyCallBackEvent);
    
    //set the "world" property value as 2222[than the function "HelloWorld2::OnPropertyCallBackEvent" will be called]
    pObject->SetPropertyInt("World", 2222);
}

int NFCHelloWorld2::OnPropertyCallBackEvent( const NFGUID& self, const std::string& strProperty, const NFData& oldVar, const NFData& newVar)
{
    
    std::cout << "OnPropertyCallBackEvent Property: " << strProperty << " OldValue: " << oldVar.GetInt() << " NewValue: " << newVar.GetInt() << std::endl;

    return 0;
}

```

2. We pack the message body as a string stream by Protocol-buf

```C++
int NFCHelloWorld2::OnPropertyCallBackEvent( const NFGUID& self, const std::string& strProperty, const NFData& oldVar, const NFData& newVar)
{
    
    std::cout << "OnPropertyCallBackEvent Property: " << strProperty << " OldValue: " << oldVar.GetInt() << " NewValue: " << newVar.GetInt() << std::endl;

    NFMsg::MultiObjectPropertyList xPublicMsg;
    NFMsg::MultiObjectPropertyList xPrivateMsg;

    NFMsg::ObjectPropertyList* pPublicData = xPublicMsg.add_multi_player_property();
    NFMsg::ObjectPropertyList* pPrivateData = xPrivateMsg.add_multi_player_property();

    if (pPropertyInfo->GetPublic())
    {
        NFMsg::PropertyInt* pDataInt = pPublicData->add_property_int_list();
        pDataInt->set_property_name(pPropertyInfo->GetKey());
        pDataInt->set_data(pPropertyInfo->GetInt());
    }

    if (pPropertyInfo->GetPrivate())
    {
        NFMsg::PropertyInt* pDataInt = pPrivateData->add_property_int_list();
        pDataInt->set_property_name(pPropertyInfo->GetKey());
        pDataInt->set_data(pPropertyInfo->GetInt());
    }

    return 0;
}
```
3. We send the string stream to the client by networking and the user's ID.

```C++

SendMsgPBToGate(NFMsg::EGMI_ACK_OBJECT_PROPERTY_ENTRY, xPrivateMsg, identOther);

```

Actually, we can add the observer for all props when a object has been created, then we just one module can help us to send the message to the clients, this data mapping.

# 7 The Interface Oriented Design and Data-Oriented Design


# 8 Parallel computing

General speaking, parallel computing is a type of computation in which many calculations or the execution of processes are carried out simultaneously. Large problems can often be divided into smaller ones, which can then be solved at the same time.

# 9 Data tracking

# 10 Networking module

# 11 Saving data for players

# 12 Fighting with monster