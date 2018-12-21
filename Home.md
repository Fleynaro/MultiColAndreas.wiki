Welcome to the MultiColAndreas wiki!

Original Wiki:
https://github.com/Pottus/ColAndreas/wiki/Instructions#installing

## MultiColAndreas
New functions:
> **CA_AttachObjectToObject**(index1, index2, Float:x, Float:y, Float:z, Float:rx, Float:ry, Float:rz); //attach index2 to index1             
> **CA_DetachObject**(index);

The new parameter **world** in existing functions:
> **CA_CreateObject**(modelid, Float:x, Float:y, Float:z, Float:rx, Float:ry, Float:rz, bool:add = false, world = 0);     
> **CA_RayCastLine**(Float:StartX, Float:StartY, Float:StartZ, Float:EndX, Float:EndY, Float:EndZ, &Float:x, &Float:y, &Float:z, world = 0);

Setting **world** to _CA_ALL_WORLDS_ make CA object visible through all worlds.