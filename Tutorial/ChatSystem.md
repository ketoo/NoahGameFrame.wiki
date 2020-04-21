
聊天系统，此教程主要展示了，如何使用NF发送一条消息给场景内（房间内）的人，或者发一条消息给全世界

代码会列在这里，使用者，请根据此教程编写相关代码并且编译，以便加强对nf对理解。


1. 首先，在发消息之前，我们需要有一个消息id 和消息结构体，以方便前端和后端解包匹配（NF源码已经有了）

NFDefine.proto

	REQ_CHAT								= 350;
	ACK_CHAT								= 351;


NFMsgShare.proto

message ReqAckPlayerChat
{
	enum EGameChatChannel
	{
		EGCC_GLOBAL = 0;
		EGCC_CLAN = 1;
		EGCC_FRIEND = 2;
		EGCC_BATTLE = 3;
		EGCC_TEAM = 4;
		EGCC_ROOM = 5;
	}
	enum EGameChatType
	{
		EGCT_TEXT= 0;
		EGCT_VOICE = 1;
		EGCT_EMOJI = 2;
		EGCT_DONATE_HERO = 10;
		EGCT_DONATE_BUILDING = 11;
		EGCT_DONATE_ITEM = 12;
	}

	Ident	player_id = 1;
	bytes 	player_name = 2;
	bytes 	player_hero_id = 3;
	bytes 	player_hero_level = 4;
	EGameChatChannel  chat_channel = 5;
	EGameChatType  chat_type = 6;
	bytes chat_info = 7;
	Ident	target_id = 8;
}


3. 运行 NFComm/NFMessageDefine/cpp.bat 和 NFComm/NFMessageDefine/cs.bat (cpp.sh cs.sh) 产生 cpp 代码和cs代码，然后把cs代码（_Out/NFDataCfg/client/的所有目录） copy到客户端的Assets/Resources/NFDataCfg/ 目录里面去



4. 添加一个Plugin和module(目录：NoahFrame/Tutorial/NFTutorialChatPlugin)

添加plugin (NFTutorialChatPlugin) 和module (NFTutorialChatModule)

CMakeLists.txt
add_subdirectory(NFTutorialChatPlugin)


5. 服务器AfterInit初始化对时候，添加网络消息对“观察者”函数

```
bool NFTutorialChatModule::AfterInit()
{
	m_pNetModule->AddReceiveCallBack(NFMsg::REQ_CHAT, this, &NFTutorialChatModule::OnClientChatProcess);

	return true;
}

void NFTutorialChatModule::OnClientChatProcess(const NFSOCK nSockIndex, const int nMsgID, const char* msg, const uint32_t nLen)
{
	CLIENT_MSG_PROCESS( nMsgID, msg, nLen, NFMsg::ReqAckPlayerChat);

	switch (xMsg.chat_channel())
	{
	case NFMsg::ReqAckPlayerChat::EGCC_GLOBAL:
	{
		m_pNetModule->SendMsgPBToAllClient(NFMsg::ACK_CHAT, xMsg);
	}
	break;
	case NFMsg::ReqAckPlayerChat::EGCC_ROOM:
	{
		const int sceneID = m_pKernelModule->GetPropertyInt(nPlayerID, NFrame::Player::SceneID());
		const int groupID = m_pKernelModule->GetPropertyInt(nPlayerID, NFrame::Player::GroupID());

		m_pGameServerNet_ServerModule->SendGroupMsgPBToGate(NFMsg::ACK_CHAT, xMsg, sceneID, groupID);
	}
	break;
	default:
		break;;
	}
}
```

6. 客户端按钮事件，发送信息


7. 当客户端发送消息之后，“观察者”函数会被nf系统调用，此时我们把客户端发送对消息，发送给房间内的人
```
m_pGameServerNet_ServerModule->SendGroupMsgPBToGate(NFMsg::ACK_CHAT, xMsg, sceneID, groupID);
```

That's all.