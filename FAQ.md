## Frequently Asked Questions ##

#### How to compile and run the framework? ####

An always up-to-date explanation how to build and run the framework can be found in the [README.md](../tree/master/README.md).

#### Where is the application entry point (the `main()` function)? ####

The entry point is located in the [NFPluginLoader Module](../tree/master/NFComm/NFPluginLoader/NFPluginLoader.cpp). As the name suggests, it loads plugins at runtime dynamically. Which plugins it loads depends on the settings in the [Plugin.xml](../tree/master/_Out/Server/Debug/Plugin.xml) (or [release variant](../tree/master/_Out/Server/Release/Plugin.xml) respectively).

The whole framework is written in a way such that it is not necessary to change the main function; everything can be done by creating and loading custom plugins. The following sequence diagram shows in which order the framework executes what:

![sequence diagram for the load process of plugins](http://blog.noahframe.com/wp-content/uploads/2016/01/Plugin.jpg)

#### What is the concept of the `Execute()` function and how to synchronize the client? ####

The `Execute()` function is called for every frame on the server (basically the `update()` function of a game client). That doesn't mean it is directly related to the client though; the client is completely independent from the server. The client can run at a completely different frame rate than the server.

#### How to add new attributes to entities? ####

The framework uses a data-driven design which allows for such changes outside of the framework code. Attributes defined in Excel files located in [_Out/Server/NFDataCfg/Excel_Ini](../tree/master/_Out/Server/NFDataCfg/Excel_Ini) will be transformed into code by utilizing the `NFFileProcess` application that will be located in [_Out/Server/NFDataCfg/Tool](../tree/master/_Out/Server/NFDataCfg/Tool) after building the framework.

Besides the property name, also type and attributes can be defined:
- **Public:** Whether to inform the client of other players about changes of this attribute. For example, you may want to broadcast changes to the player level, but not to the players experience value, because other players can only see the level but not the experience points. If other players should not know about this property, set the attribute to `FALSE`.
- **Private:** Whether to inform the client about changes to this property. If this property is only meant to be visible to the server but not to the client, this attribute should be set to `FALSE`.
- **Save:** Whether the property should be persisted in the database (i.e. the state should be stored on logout). This attribute should be set to `FALSE` for transient properties (e.g. a calculated `total_hp` property that combines character HP and equipment HP).
- **Cache:** TODO
- **Ref:** TODO
- **Upload:** TODO
- **Desc:** A small description for the property.

Example:
To add the new attribute `Test` to the `Player` entity open the [Player.xlsx](../tree/master/_Out/Server/NFDataCfg/Excel_Ini/Player.xlsx) and add a new `Property` like shown below:

![adding new property to the player entity](http://blog.noahframe.com/wp-content/uploads/2016/02/addproperty_test.png)

#### Is there a client available for the framework? ####

Yes, a client library with a small demo project for the Unity Engine exists and can be found [here](../tree/master/_Out/Server/ClientBin/source).

#### Are there any design documents available? ####

Currently only chinese design documents are available in [Introduction](../tree/master/Introduce). A series of blog posts about the design decisions can be found on the [blog](http://blog.noahframe.com/?cat=1).

#### Is the framework multi-threaded? ####

The main logic execution is written in single-threaded style, only the network library [libevent](https://github.com/libevent/libevent) and the actor model library [Theron](http://www.theron-library.com/) use multiple threads for their execution.

#### What to do if the application cannot bind to port or connect to the database? ####

First check your settings in the [Server.xlsx](../tree/master/_Out/Server/NFDataCfg/Excel_Ini/Server.xlsx) and [SqlServer.xlsx](../tree/master/_Out/Server/NFDataCfg/Excel_Ini/SqlServer.xlsx). Then run the `NFFileProcess` application in [the Tool directory](../tree/master/_Out/Server/NFDataCfg/Tool) and restart your server.

#### What to do about a Theron memory leak? ####

If you get an error like
```
Detected build differences between Theron library and user code
Client: 6.00.64bit.64bytes.gcc.cpp11.posix.unhandled.build
Library: 6.00.64bit.64bytes.gcc.debug.cpp11.posix.alloc.unhandled.build
FAIL in Include/Theron/DefaultAllocator.h (283): DefaultAllocator detected memory leaks
    NFPluginLoader_d: Include/Theron/Assert.h:148: void Theron::Detail::Fail(const char*, unsigned int, const char*): Assertion `false’ failed
```
it is mostly because the Makefile does not distinguish between the debug and release build when it comes to object files (all `.o` files are build in the `.objs` directory). Using two different folders for the build of each debug and release can help here:
```
OBJDIR_DEBUG_X64 = .objs_d
OBJDIR_RELEASE_X64 = .objs_r
```