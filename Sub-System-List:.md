|SI.No|Sub System Name|
|-----|---------------|
|1.|Movement(Right, Left, Forward, Backward)|
|2.|Remote control|
|3.|Digging(By rolling the bucket roller)|
|4.|Unloading|


### Movement(Right,Left,Forward,Backward):

|     |Remote control|Digging|Unloading|
|-----|--------------|-------|---------|
|Energy Interaction|Yes|No|No|
|Data Interaction|No|No|No|
|Material Interaction|No|Yes|No|
|Spatial Interaction|No|Yes|Yes|
### Explanation: The motion of the bot is mainly controlled by remote. The energy will be transmitted in the form of signals. other than energy, there is no other interaction between subsystem 1(Movement) to subsystem 2(remote control).during movement of the bucket there is material and spatial interaction between them and also there is a movement during unloading. 

### Remote control:

|     |Movement|Digging|Unloading|
|-----|--------|-------|---------|
|Energy Interaction|No|No|No|
|Data Interaction|Yes|Yes|Yes|
|Material Interaction|No|No|No|
|Spatial Interaction|No|No|No|
### Explanation: All the activities of the bot like movement, digging and unloading are controlled by remote.so there is a data interaction between subsystem 1(movement) with all the subsystems. and there is no other interaction between subsystem 2(Remote control) with other subsystems.

### Digging:

|     |Movement|Remote control|Unloading|
|-----|--------|--------------|---------|
|Energy Interaction|No|No|No|
|Data Interaction|No|No|No|
|Material Interaction|No|No|Yes|
|Spatial Interaction|Yes|No|Yes|
### Explanation: while digging the land, there is a material interaction between the bucket and the land. and also there will be a spatial interaction between subsystem 3(digging) to subsystem 1(Movement) and subsystem 4(Unloading).there is no other interaction of subsystem 3(digging) with other subsystems.  

### Unloading:

|     |Movement|remote control|Digging|
|-----|--------|--------------|-------|
|Energy Interaction|No|No|No|
|Data Interaction|No|No|No|
|Material Interaction|Yes|No|Yes|
|Spatial Interaction|Yes|No|Yes|
### Explanation: There is a material and spatial interaction of subsystem 4(Unloading) with subsystem 1(movement) and subsystem 3(digging).that is while unloading of materials, there is a movement of bucket and interaction of materials.there is no other interaction of unloading with other subsystems. 