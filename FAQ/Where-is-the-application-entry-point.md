
### Where is the application entry point (the `main()` function)? ###

Just search "int main(int argc, char* argv[])" you will know where is the entry point.

The entry point file is located in the [NFServer Module](https://github.com/ketoo/NoahGameFrame/blob/master/NFComm/NFServer/NFServer.cpp). 

As the name suggests, it loads plugins at runtime dynamically(or link the library under static mode). Whether the plugin is loaded depends on the settings in the [Plugin.xml](https://github.com/ketoo/NoahGameFrame/tree/master/_Out/NFDataCfg/Debug/Plugin.xml) (or [release variant](https://github.com/ketoo/NoahGameFrame/tree/master/_Out/NFDataCfg/Release/Plugin.xml) respectively).

The whole framework is written in a way such that it is not necessary to change the main function; everything can be done by creating and loading custom plugins.

How to debug?

See [https://github.com/ketoo/NoahGameFrame/wiki/How-to-run-the-Helloworld](https://github.com/ketoo/NoahGameFrame/wiki/How-to-run-the-Helloworld)