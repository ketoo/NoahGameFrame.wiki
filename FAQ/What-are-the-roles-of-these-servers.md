
# Architecture
![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/NF_server_arch.png)

## Master Server
Regarding Master Server, the plugin named NFMasterNet_ServerPlugin holding all Wolrd Server peers and Login Server peers. Besides, the plugin NFMasterNet_HttpServerPlugig provides the HTTP service to expand more feature.

### Master: Handling Login Server Peers (NFMasterNet_ServerPlugin)

```
 NFMasterNet_ServerModule::OnLoginRegisteredProcess
```
The Master called the OnLoginRegisteredProcess function when a Login Server registered to the Master Server

```
NFMasterNet_ServerModule::OnRefreshLoginInfoProcess
```
The Master called the OnLoginRegisteredProcess function when a Login Server reported the state to the Master Server

### Master: Handling World Server Peers (NFMasterNet_ServerPlugin)

```
NFMasterNet_ServerModule::OnWorldRegisteredProcess
```
The Master called the OnWorldRegisteredProcess function when a World Server registered to the Master Server

```
NFMasterNet_ServerModule::OnRefreshWorldInfoProcess
```
The Master called the OnRefreshWorldInfoProcess function when a World Server reported the state to the Master Server

### Master: Providing Http Services (NFMasterNet_HttpServerPlugin)

-----------------------------------------------------

## Login Server
The plugin named NFLoginNet_ServerPlugin holding all client peers when the front-end first time connect to the back-end, once the front-end got the proxy information then disconnect from the Login Server.

### Login: Handling Client Peers (NFLoginNet_ServerPlugin)

```
NFLoginLogicModule::OnClientConnected
```
The Login Servers call the OnClientConnected operation once one client has connected to the Login Server.

### Login: Handling Client Requests (NFLoginLogicPlugin)

```
NFLoginLogicModule::OnLoginProcess
```
### Login: Providing Http Services (NFLoginNet_HttpServerPlugin)


-----------------------------------------------------


## World Server
The World Server holding all Game Server peers, DB Server peers and Proxy Server peers. Additionally, the World Server responses for reporting the Proxy-State and Game State to the Master Server. Besides, the World Server responses some business that cross Game Server (NFWorldLogicPlugin).


### World: Handling Game Server Peers (NFWorldNet_ServerPlugin)

```

    void OnGameServerRegisteredProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen);
    void OnGameServerUnRegisteredProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen);
    void OnRefreshGameServerInfoProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen);

```

### World: Handling DB Server Peers (NFWorldNet_ServerPlugin)
```
	void OnDBServerRegisteredProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen);
	void OnDBServerUnRegisteredProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen);
	void OnRefreshDBServerInfoProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen);

```

### World: Handling Proxy Server Peers (NFWorldNet_ServerPlugin)
```
    void OnProxyServerRegisteredProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen);
    void OnProxyServerUnRegisteredProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen);
    void OnRefreshProxyServerInfoProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen);
```


The Game Servers call the ServerReport function when the Proxy Server or Game Server connected to the World Server or disconnected, this function describes how the game servers report their current workload to the World Server.

```
NFCWorldNet_ServerModule::SynGameToProxy
```

The World Servers call the SynGameToProxy function when the Proxy Server or Game Server connected to the World Server or disconnected, this function describes how the world servers report the game state to the Proxy Server.

### Register
The World Servers call the Register operation once after they are connected to the Master Server.

World: Handling Game Server Peers

World: Handling Proxy Server Peers
```
OnProxyServerRegisteredProcess
OnRefreshProxyServerInfoProcess
```

World: Reporting World states to the Master



-----------------------------------------------------

## Game Server

### Game Server: Handling Proxy Peers

### Game Server: Reporting the Game States to the World

```
NFCGameServerToWorldModule::ServerReport
```

-----------------------------------------------------

## Proxy Server

### Proxy Server: Handling Client Peers


### Proxy Server: Reporting Proxy States to the Master

-----------------------------------------------------

## DB Server

### DB Server: Handling Client Peers


### DB Server: Reporting Proxy States to the Master