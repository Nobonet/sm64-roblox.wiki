# Surface Classes
This page lets you know how to define some surface classes for [BaseParts](https://create.roblox.com/docs/reference/engine/classes/BasePart). It's mainly the use of tags and attributes.

[Click here to see the list of available surface classes.](https://github.com/Nobonet/sm64-roblox/blob/main/client/Enums/SurfaceClass.lua)

## Floor surface classes

TODO

## Surface planes
Surface planes only act when Mario's under the height of where the raycast hit them [(example)](https://github.com/n64decomp/sm64/blob/9921382a68bb0c865e5e45eb594d9c64db59b1af/src/game/mario.c#L1361). They also cannot be overriden by floor/ceil detection, and extend downwards semi-infinitely.

You'd want to have [CanCollide](https://create.roblox.com/docs/reference/engine/classes/BasePart#CanCollide) set to [false](https://create.roblox.com/docs/luau/booleans) for these planes.
- **Poison/toxic gas cloud plane**
  - These planes make Mario start taking damage over time. To use this, add a tag to a [BasePart](https://create.roblox.com/docs/reference/engine/classes/BasePart) named "PoisonGasCloud".
  - ![gas cloud properties](https://github.com/user-attachments/assets/822033ab-7191-419f-ad0b-3c4d82faeab7)
  - ![poisongascloud](https://github.com/user-attachments/assets/081a8f49-2283-4d4d-b8e7-0b0a340dc967)
- **Water planes**
  - Standard water plane, if you don't intend on using Roblox terrain water. To use this, add a tag to a [BasePart](https://create.roblox.com/docs/reference/engine/classes/BasePart) named "Water".
  - ![water properties](https://github.com/user-attachments/assets/8cb714b8-45ff-4216-9db5-44f35b7d815f)
  - ![ignore the hands](https://github.com/user-attachments/assets/7255c348-173d-4b8b-a273-d681d35dd063)
