# Selected Design
As per the score of the PUGH Chart and the justification table, the selected design is design number 3

# Sub-Systems
![](https://user-images.githubusercontent.com/46956136/53076455-b5ab5280-3515-11e9-9afa-0e7db63ed9fc.png)
# List of Sub Systems

1. User Interface System(CONNECTIVITY)
2. Locomotion(Movement by wheels)
3. Excavation
4. Collection and Dumping

# Interaction Among the Sub Systems

## User Interface System
|COnnectivity and contol||Locomotion|Excavation |Collection and Dumping|
|---|----|---|----|----|
||Material|0|0|0|
||Data|1|1|1|
||Energy|0|0|0|
||Spatial|0|0|0|
* User Interface System to Locomotion system (Data)- user interface system sends data in form of commands from the user to the Locomotion system
* User Interface System to excavation system(Data)- user interface system sends commands to excavate the soil surface to the excavation system.
* User Interface System to collection system and Storage System (Data)- it sends commands to the collect the soil sample to the collection system.

## Locomotion
|Locomotion||Connectivity and control|Excavation |Collection and Dumping|
|---|----|---|----|-----|
||Material|0|0|0|
||Data|1|0|0|
||Energy|0|0|0|
||Spatial|0|1|1|
* Locomotion System and User Interface System (Data)- user interface system commands it to move to the destination location.
* Locomotion System is in contact with all other subsystems except user interface system.
## Excavation
|Excavation||Connectivity and control|Locomotion |Collection and dumping|
|---|----|---|----|----|
||Material|0|0|0|
||Data|1|0|0|
||Energy|0|0|0|
||Spatial|0|0|0|
* Excavation System and User Interface System (Data)- user interface system commands it to move to the destination location.
## Collection and Dumping
|Collection and dumping||Connectivity and control|Locomotion |Excavation |
|---|----|---|----|----|
||Material|0|0|0|
||Data|1|0|0|
||Energy|0|0|0|
||Spatial|0|0|0|
* Excavation System and User Interface System (Data)- user interface system commands it to move to the destination location.