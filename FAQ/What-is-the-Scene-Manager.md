

# Scene management

![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/scene_group.png)

Swapping between two scenes:

Below the chart shows the flow about how to swap from the scene 1 (group 4) to the scene 2 (group 6):
![](https://github.com/ketoo/NoahGameFrame/blob/master/Introduce/img/swap_scene.png)

NFObjects in the scene are divided into 3 parts: **Self Player(Self), Other Players(OP), Other Objects(OO)**. Clients will receive NFObjects data in 3 steps:
* Receive NFObject Id: ObjectEnterEvent, ObjectLeaveEvent
* Receive NFOBject Properties: PropertyEnterEvent
* Receive NFOBject Records: RecordEnterEvent

Below steps shows the data flow swapping from the scene 1 (group 4) to the scene 2 (group 6):
1. Stage 1 - **Self** leaves group 4 to group 0 (scene 1, group 4 -> scene 1, group 0)

* Tell **OP** : **Self** _id_ leaves.

* Tell **Self** : **OP** _id_ leaves.

* Tell **Self** : **OO** _id_ leaves.

2. Stage 2 - **Self** enter scene 2 (scene 1, group 0 -> scene 2, group 0)

* Tell **Self** : Property [SceneID] changed.

3. Stage 3 - **Self** enter group 6 from group 0 (scene 2, group 0 -> scene 2, group 6)

* Tell **OP** : **Self** _id_ enters.

* Tell **Self** : **OP** _id_ enters.

* Tell **Self** : **OO** _id_ enters.

* Tell **Self** : **OP** _properties_ enter. 

* Tell **Self** : **OP** _records_ enter.

* Tell **OP** : **Self** _properties_ enter.

* Tell **OP** : **Self** _records_ enter.
