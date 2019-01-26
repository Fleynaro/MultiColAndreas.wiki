Welcome to the MultiColAndreas wiki!

Original Wiki:
https://github.com/Pottus/ColAndreas/wiki/Instructions#installing

# MultiColAndreas
### New functions and parameters:

Object attaching
> **CA_AttachObjectToObject**(index1, index2, Float:x, Float:y, Float:z, Float:rx, Float:ry, Float:rz); _//attach index2 to index1_             
> **CA_DetachObject**(index);

Vehicle & Player collision detection
> **CA_AddVehicle**(vehicleid); _//make collision detection for a vehicle_                                          
> **CA_AddPlayer**(playerid); _//make collision detection for a player_                                          
> **CA_RemoveVehicle**(vehicleid);                                           
> **CA_RemovePlayer**(playerid);                                           
> **CA_StartUpdate**(delay); _//start updating collision model positions. This should be added in the begining of your gamemode. The parameter delay should be set to 50-200ms._

The new parameter **world** in existing functions:
> **CA_CreateObject**(modelid, Float:x, Float:y, Float:z, Float:rx, Float:ry, Float:rz, bool:add = false, **world = 0**);     
> **CA_RayCastLine**(Float:StartX, Float:StartY, Float:StartZ, Float:EndX, Float:EndY, Float:EndZ, &Float:x, &Float:y, &Float:z, **world = 0**);                                                                   
> **CA_RayCastLineExtraID**(type, Float:StartX, Float:StartY, Float:StartZ, Float:EndX, Float:EndY, Float:EndZ, &Float:x, &Float:y, &Float:z, **&model, world = 0**);                                                   
> etc...


Setting **world** to _CA_ALL_WORLDS_ make CA object visible through all worlds.
> **CA_RayCastLine**(StartX, StartY, StartZ, EndX, EndY, EndZ, &x, &y, &z, **_CA_ALL_WORLDS_**);