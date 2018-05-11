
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