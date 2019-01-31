
### Where is the application entry point (the `main()` function)? ###

The entry point is located in the [NFPluginLoader Module](../tree/master/NFComm/NFPluginLoader/NFPluginLoader.cpp). As the name suggests, it loads plugins at runtime dynamically. Which plugins it loads depends on the settings in the [Plugin.xml](../tree/master/_Out/Server/Debug/Plugin.xml) (or [release variant](../tree/master/_Out/Server/Release/Plugin.xml) respectively).

The whole framework is written in a way such that it is not necessary to change the main function; everything can be done by creating and loading custom plugins. The following sequence diagram shows in which order the framework executes what:

![sequence diagram for the load process of plugins](http://blog.noahframe.com/wp-content/uploads/2016/01/Plugin.jpg)
