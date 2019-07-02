### How to login with a new account

When you download NF from GitHub and run NF, you can log in with an account and password without sign in as NF sign in your account automatically by default.


https://github.com/ketoo/NFClient

The clients of NoahGameFrame, which include unity3d client and cocos2d client.

Unity3D:

Download the project and open project with unity3d
Start NF servers
Change the IP as your servers' IP (NFRoot::Start)
Run the client.


If you want to debug the login process to learn more knowledge about NF, please have a look at the Class "NFLoginLogicModule" as below:

```
class NFLoginLogicModule
    : public NFILoginLogicModule
{
public:
    NFLoginLogicModule(NFIPluginManager* p)
    {
        pPluginManager = p;
    }

    virtual bool Init();
    virtual bool Shut();
    virtual bool ReadyExecute();
    virtual bool Execute();

    virtual bool AfterInit();

    virtual void OnLoginProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen);

protected:
	NFINetModule* m_pNetModule;
	NFILogModule* m_pLogModule;
	NFIAccountRedisModule* m_pAccountRedisModule;
private:
};
```




Happy fun.








