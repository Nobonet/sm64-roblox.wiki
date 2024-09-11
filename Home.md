# sm64-roblox extended
### Huh?
- This fork aims to add more to the [sm64-roblox project by @MaximumADHD](https://github.com/MaximumADHD/sm64-roblox), to include gameplay content like Mario's Health, Quicksand, Hangable ceils, Squishing surfaces (e.g thwomps), and so on. I will also add more than just that, such as how you can switch between vanilla code and custom code (e.g. vanilla wall-kicks <--> wall sliding).

### Some of these actions are inaccessible by normal means?
- This time, you're on your own here. More than that, I cannot promise. You'll have to find a way of how and when to activate these.
```c
// Example code snippet from n64decomp, triggering FIRST_PERSON
// https://github.com/n64decomp/sm64/blob/9921382a68bb0c865e5e45eb594d9c64db59b1af/src/game/mario.c#L1385

// if gCameraMovementFlags:Has(CamMove.C_UP_MODE) then
if (gCameraMovementFlags & CAM_MOVE_C_UP_MODE) {
    // if m.Action:Has(ActionFlags.ALLOW_FIRST_PERSON) then
    if (m->action & ACT_FLAG_ALLOW_FIRST_PERSON) {
        // m.Input:Add(InputFlags.FIRST_PERSON)
        m->input |= INPUT_FIRST_PERSON;
    // else
    } else {
        // gCameraMovementFlags:Remove(CamMove.C_UP_MODE)
        gCameraMovementFlags &= ~CAM_MOVE_C_UP_MODE;
    } // end
} // end
```

# Content
- **Surface Classes**
  - Learn how to use the provided SurfaceClasses [here](https://github.com/Nobonet/sm64-roblox/wiki/Surface-Classes).
- **Interaction Module**
  - To learn how to quickly apply effects to Mario, such as Damage and Knockback (likely from your entity objects as the source) [here](https://github.com/Nobonet/sm64-roblox/wiki/Interaction-Module).

# Miscellaneous content

## Code FFlags
By digging through the code, you may notice variables prefixed by `FFLAG_` at the very top. These variables switch between custom code OR standard, default decomp ported code.

### From other repositories
- `SM64.Client.Mario.Automatic, FFLAG_BETTER_HANGING, default false`: Better hangable ceiling controls. [This is ported from HackerSM64.](https://github.com/HackerN64/HackerSM64/)
- `SM64.Client.Game.PlatformDisplacement, FFLAG_USE_INERTIA, default false`: Enables Inertia propulsion when Mario is in the air, gained by AssemblyVelocity platforms. [This is ported from HackerSM64.](https://github.com/HackerN64/HackerSM64/)
- `SM64.Client.Mario.Airborne, FFLAG_WALL_SLIDING, default false`: Enables Wall sliding, as seen in modern titles, instead of bonking and a frame timer. [This is ported from SM64Plus.](https://github.com/MorsGames/sm64plus/)
### **Cheat**
Cheat-type code.
- `SM64.Client.Mario, FFLAG_DEGREELESSNESS_MODE, default false`: Enables god mode, health-wise.
- `SM64.Client.Mario, FFLAG_FLOOR_NEVER_SLIPPERY, default false`: Floor slipperiness is always NOT_SLIPPERY.
### **Other**
- `SM64.Client, FFLAG_AUTO_RESET_ON_DEAD, default true`: Built-in auto reset solution. If you handle this on your own, remove or disable anything related to it.
### **Fix**
Code that fixes or drastically changes some behavior, as to get a better result.
- `SM64.Client.Mario, FFLAG_FIX_WALLCUCKING, default false`: Picks the best wall depending on Mario's facing angle. (See [Kaze's video on this topic](https://youtu.be/TSCzC-WECw8?t=42))
- `SM64.Client.Mario, FFLAG_CONTINUOUS_INSTEAD_OF_QSTEP, default false`: Makes mario run in continuous single steps then cast a ray to verify collision between them. (See [Kaze's video on this topic](https://youtu.be/TSCzC-WECw8?t=89))