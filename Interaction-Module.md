# What's this for?
The [interaction module](https://github.com/Nobonet/sm64-roblox/blob/main/client/Game/Interaction.lua) (located at SM64.Client.Game.Interaction) provides some quick ways to affect Mario in certain ways, such as Knockback & damage.

For the sake of keeping things simple, I'll be avoiding the SM64 Objects shenanigans by using Position vector3s and BaseParts. Feel free to implement it yourself if you wish to (goodluckhavefun).

This module is based on [interaction.c](https://github.com/n64decomp/sm64/blob/master/src/game/interaction.c)

# Methods

## First thing first
  - These can only be ran on the Client-side (via **LocalScript** or a **Script with the [RunContext](https://devforum.roblox.com/t/live-script-runcontext/1938784) set to Client**).
  - You need to provide Mario's data table. You can quickly access it via `shared.LocalMario`.
  - On some occasions you may need to use other utilities like Util.ToSM64 for converting units, the Enums dictionary, etc. for these methods. Careful!

## InteractDamage(m: Mario, point: Vector3, damage: number): boolean
Applies damage to Mario and sets him in a knockback state, depending on the amount of damage. Returns a boolean indicating whether or not it succeeded.
  - **m**: Mario's data table
  - **point**: A point in the world where Mario received the damage, in SM64 units (If it's not in SM64 units, do `Util.ToSM64(point)`)
  - **damage**: The amount of damage to inflict Mario (Defaults to 0)
```luau
-- InteractDamage example
local position = Util.ToSM64(somePart.Position)
if Interaction.InteractDamage(shared.LocalMario, position, 4) then
    print("Inflicted damage upon Mario")
else
    print("Mario is invulnerable, damage failed")
end
```

## InteractFlame(m: Mario): boolean
Sets Mario on the Burning-while-running-and-stuff action. Returns a boolean indicating whether or not it succeeded.
  - **m**: Mario's data table
```luau
-- InteractFlame example
if Interaction.InteractFlame(shared.LocalMario) then
    print("mario is BURNING!!!!!")
else
    print("Mario is invulnerable, failed to set him on fire. Would've been Funny and cool and awesome if it did set him on fire ... Try again some other time .")
end
```

## InteractKoopaShell(m: Mario, point: Vector3): boolean
Sets Mario on the Riding shell action. Returns a boolean indicating whether or not it succeeded.
 - **m**: Mario's data table
 - **point**: The position where the Koopa shell is, in SM64 units, just so it can determine the way he received the shell more appropiately (If it's not in SM64 units, do `Util.ToSM64(point)`)
```luau
-- InteractKoopaShell example
local shell: BasePart = script.Parent

if Interaction.InteractKoopaShell(shared.LocalMario, Util.ToSM64(shell.Position)) then
    print("YOU GO MARIO!!")
else
    print("Not yet fit for skating sorry")
end
```

## InteractCap(m: Mario, capFlag: number): boolean
Makes Mario pick up an ability cap. Returns a boolean indicating whether or not it succeeded.
 - **m**: Mario's data table
 - **capFlag**: The number flag to apply on Mario, it accepts these values below:
   - `0x01` MarioFlags.NORMAL_CAP
   - `0x02` MarioFlags.VANISH_CAP
   - `0x04` MarioFlags.METAL_CAP
   - `0x08` MarioFlags.WING_CAP
```luau
-- InteractCap example
local Mario = shared.LocalMario
local MarioFlags = Mario.Enums.MarioFlags

if Interaction.InteractCap(Mario, MarioFlags.WING_CAP) then
    print("https://www.youtube.com/watch?v=I3SzwS2Coas")
else
    print("Failed to pick up wing cap")
end
```

## InteractStarOrKey(m: Mario): boolean
Sets Mario on the Star-Or-Key pickup action. Returns a boolean indicating whether or not it succeeded.

**NOTE:** Does nothing for saving which stars were collected, you have to do this on your own!
 - **m**: Mario's data table
```luau
-- InteractStarOrKey example

if Interaction.InteractStarOrKey(shared.LocalMario) then
    print("congraudlations you got new stare")

    -- Like said before, you have to do it yourself if you wish to save stars

    -- method 1: firing
    -- it's up to you to care about cheaters
    -- (you could probably just add a sanity check for reasonable touch distance i guess?)
    Server.SetStarCollected:FireServer(StarID, true)
    -- method 2: some global client-side table
    playerData.StarsCollected[StarID] = true
else
    print("Can't do that right now buddy.")
end
```

## InteractPole(m: Mario, pole: BasePart): boolean
Makes Mario climb on a part that should act as a vertical pole, like trees or DDD moving poles. Returns a boolean indicating whether or not it succeeded.

- **m**: Mario's data table
- **pole**: The part Mario will climb on

```luau
-- InteractStarOrKey example
local Pole: BasePart = script.Parent
local Mario = shared.LocalMario

if Interaction.InteractPole(Mario, Pole) then
    print("I ran out of ideas for print messages")
end
```

- **Usage notes**
  - Poles use extents size, so don't worry about strict part rotation (If the part's size is `16, 1, 1` and the part's rotation is `0, 0, 90` it will still work just fine)
  - Poles cannot be slanted, can only apply vertical movement
  - Supports horizontally moving parts, but not vertically moving
  - It's recommended for the pole part to have CanCollide off, and the hitbox to be bigger (use an invisible touch part OR a mesh along with scale)

# Full examples

## Touched event damage
Let's make a part that damages Mario when touched, using a [RunContext.Client Script](https://devforum.roblox.com/t/live-script-runcontext/1938784).

Careful with the Update hz difference between Roblox and SM64, incorrect things may happen!

- Let's define our LocalPlayer (us). If you haven't remembered in the slightest somehow, this must be ran in a Client script. Then, declare the part that we want to listen to the Touched signal to.
```luau
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

local Part: BasePart = script.Parent
```

- Next, let's define the stuff from the SM64 folder. For this, we just need Interaction and Util.
```luau
local SM64 = workspace.SM64 -- Change path if you put it somewhere else
local Interaction = require(SM64.Client.Game.Interaction)
local Util = require(SM64.Client.Util)
```

- Now we just get Mario from the `shared` table.
```luau
-- You can do this if you worry about this script loading before Mario does.
local Mario; do
    repeat task.wait() until shared.LocalMario
    Mario = shared.LocalMario
end

-- If you just program good, you don't.
local Mario = shared.LocalMario
```

- We've prepared every variable we need so far. Let's go on and make a function that runs once the Touched event has been fired.
```luau
local function onTouched(hit: BasePart)
    local LocalCharacter = LocalPlayer.Character -- Our client character
    local Humanoid = hit.Parent:FindFirstChildWhichIsA("Humanoid") -- The humanoid that touched this part

    -- We want to check if the Character that touched this part was us, the LocalPlayer.
    if Mario and (LocalCharacter and Humanoid and Humanoid:IsDescendantOf(LocalCharacter)) then
        -- Apply damage on Mario, if possible. We make sure the Position is in SM64 units.
        -- Let's say we're doing just 1 slice of damage.
        -- Mario and this function already handles i-frames on their own, so we don't have to worry.
        Interaction.InteractDamage(Mario, Util.ToSM64(Part.Position), 1)
    end
end
```

- That's it, let's hook it up, then watch the magic happen. Unless there was a mistake on your end...
```luau
Part.Touched:Connect(onTouched)
```

## Auto-completion

Need the intellisense autocompletion for Mario? You can fetch the type here.
(Not sure what this is? Check out the [Type checking documentation](https://create.roblox.com/docs/luau/type-checking).)

```luau
-- Fetch SM64 and the Mario module.
local SM64 = workspace.SM64
local Mario = require(SM64.Client.Mario)
-- Get our type from here.
type Mario = Mario.Mario
-- Done! The auto-complete should detect it automatically.
local Mario: Mario = shared.LocalMario
```

![](https://github.com/user-attachments/assets/b4a2b5a5-7c00-4d26-bb28-841095871edd)

# See you next time
Go ahead and make something cool with these!

You can always come back here if you forgot something, or if there's something new to see.

<img src="https://github.com/user-attachments/assets/e77086ca-7b04-45a2-954e-44879ce1668a" width="100" height="128">