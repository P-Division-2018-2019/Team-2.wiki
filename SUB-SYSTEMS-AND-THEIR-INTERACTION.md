# Selected Design
As per the score of the PUGH Chart and the justification table, the selected design is design no. 1

# Clustering of Sub-Systems
![](https://github.com/h-division-2018-2019-even/Repo-11/blob/master/glass%20box%203.png)

# List of Sub Systems
1. User Interface System
2. Locomotion
3. Excavation
4. Collection and Storage

# Interaction Between Sub-System

## User Interface System
|User Interface System||Locomotion|Excavation |Collection and Storage|
|---|----|---|----|----|
||Material|0|0|0|
||Data|1|1|1|
||Energy|0|0|0|
||Spatial|0|0|0|
* User Interface System to Locomotion system (Data)- user interface system sends data in form of commands from the user to the Locomotion system
* User Interface System to excavation system(Data)- user interface system sends commands to excavate the soil surface to the excavation system.
* User Interface System to collection system and Storage System (Data)- it sends commands to the collect the soil sample to the collection system.

## Locomotion
|Locomotion||User Interface System|Excavation |Collection and Storage|
|---|----|---|----|-----|
||Material|0|0|0|
||Data|1|0|0|
||Energy|0|0|0|
||Spatial|0|1|1|
* Locomotion System and User Interface System (Data)- user interface system commands it to move to the destination location.
* Locomotion System is in contact with all other subsystems except user interface system.
## Excavation
|Excavation||User Interface System|Locomotion |Collection and storage|
|---|----|---|----|----|
||Material|0|0|0|
||Data|1|0|0|
||Energy|0|0|0|
||Spatial|0|0|0|
* Excavation System and User Interface System (Data)- user interface system commands it to move to the destination location.
## Collection and Storage
|Collection and storage||User Interface System|Locomotion |Excavation |
|---|----|---|----|----|
||Material|0|0|0|
||Data|1|0|0|
||Energy|0|0|0|
||Spatial|0|0|0|
* Excavation System and User Interface System (Data)- user interface system commands it to move to the destination location.