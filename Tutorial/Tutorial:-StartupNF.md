NF is a plugin system, as a result, you must tell it which plugins that you want to load when startup.

Normally, NF uses _Out/NFDataCfg/Debug/Plugin.xml (_Out/NFDataCfg/Release/Plugin.xml ) as the plugin configuration file to know which plugins you want to load.

![](https://github.com/ketoo/NoahGameFrame/wiki/images/tutorial/add_plugin.png)


rund.sh (rund.bat) is to run NF with debug mode and load plugins by the configuration file where located _Out/NFDataCfg/Debug/Plugin.xml

runr.sh (runr.bat) is to run NF with release mode and load plugins by the configuration file where located _Out/NFDataCfg/Release/Plugin.xml


Before start NF, please make sure that you are running Redis database, more details please ref to: 

[https://github.com/ketoo/NoahGameFrame/wiki/How-to-debug-with-unity3d](https://github.com/ketoo/NoahGameFrame/wiki/How-to-debug-with-unity3d)



