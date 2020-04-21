In NF's world, a module must inherit the class "NFIModule" and has an interface class, then it can be managed by the plugin/module management system.

For instance, we can add a module named TestModule as below:


```

class NFITestModule : public NFIModule
{
    //interfaces
};

class NFTestModule : public NFITestModule
{
};

```


After that, we create an instance, the code as below(Here we use the plugin "NFGameServerPlugin", you can use any plugin that you want):

```

void NFGameServerPlugin::Install()
{
    REGISTER_MODULE(pPluginManager, NFITestModule, NFTestModule)
}

void NFGameServerPlugin::Uninstall()
{
    UNREGISTER_MODULE(pPluginManager, NFITestModule, NFTestModule)
}

```

That's all.