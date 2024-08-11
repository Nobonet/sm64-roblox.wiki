# sm64-roblox extended
### Huh?
- This fork aims to add more to the [sm64-roblox project by @MaximumADHD](https://github.com/MaximumADHD/sm64-roblox), to include gameplay content like Mario's Health, Quicksand, Hangable ceils, Squishing surfaces (e.g thwomps), and so on

### Some of these actions are inaccessible by normal means?
- This time, you're on your own here. More than that, I cannot promise. You'll have to find a way of how and when to call SetAction with these.
```c
// Example code snippet from n64decomp, triggering FIRST_PERSON
// https://github.com/n64decomp/sm64/blob/9921382a68bb0c865e5e45eb594d9c64db59b1af/src/game/mario.c#L1385
if (gCameraMovementFlags & CAM_MOVE_C_UP_MODE) {
    if (m->action & ACT_FLAG_ALLOW_FIRST_PERSON) {
        m->input |= INPUT_FIRST_PERSON;
    } else {
        gCameraMovementFlags &= ~CAM_MOVE_C_UP_MODE;
    }
}
```

# Content
- **Surface Classes**
  - Learn how to use the provided SurfaceClasses [here](https://github.com/Nobonet/sm64-roblox/wiki#surface-classes).