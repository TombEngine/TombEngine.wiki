Note: For the Lua API documentation (a complete list of the Lua functions and tables that interact with the engine) please see the `doc` folder packaged in your TombEngine download.

# Contents:

[1. TRLE to Lua Functions Table](#1)

[2. Obelisk Puzzle](#2)

[3. Sequence Switch Puzzle](#3)

[4. Infinite Enemy Random Respawn](#4)

<a name="1"></a>
# 1. TRLE to Lua.

## IntroductiTo start off with, this section will explain, in simple terms how actually create and program Lua Scripts specifically for Tomb Engine. For those who are familiar with Tomb Raider Next Generation (TRNG) or even Tomb Raider Level Editor (TRLE) then this guide as a gateway for veteran and new builders understand how Lua defines level scripts and how to program things in Lua for Tomb Engine. 

## Scripting A New Level

To first illustrate what files are what: see the table below.

| TRLE File   | Lua File |
| ----------- | ----------- |
| ```Script.txt```  | ```Gameflow.Lua```|
| ```English.txt```<sup>*</sup>| ```Strings.Lua``` |

<sup>*Or another language.txt depending on your preferences. For this tutorial I will refer to the file as English.txt as its the one I use.</sup>

```Gameflow.Lua``` is the file where you put all the parameters so that you can play your new level and ```Strings.Lua``` is where you add any text that you need inside. A "STRING" is just programming term for "Text" by the way. The same as before where ```Script.txt``` would be the level block and ```English.txt``` would be where you are putting the level names and the names of puzzles, keys and so on and so forth.

Now let's move on and go into the comparison a bit more deeply by taking a look at some original Tomb Raider 4 scripts and then their new Lua equivalents.

See this script from Tomb Raider IV. This will be a familiar site to many who have used the level editor or subsequent improvements. In this script, you can see that there are some puzzle items, the sky clouds' colour and speed, the level name, and the data file for the level. 

```[Level]
Puzzle= 1,Nitrous Oxide Feeder, $0004,$0300,$0000,$0000,$0000,$0002
Puzzle= 2,Car-Jack, $0000,$0400,$4000,$8000,$4000,$0002
Puzzle= 4,Roof Key, $0000,$0300,$4000,$d000,$b000,$0002
Puzzle= 5,Weapon Code Key, $0000,$0200,$8000,$c000,$0000,$0002
Puzzle= 8,Mine Detonator, $0008,$0400,$8000,$0000,$0000,$2002
PuzzleCombo= 1,1,Valve Pipe, $0004,$0300,$0000,$0000,$0000,$000a
PuzzleCombo= 1,2,Nitrous Oxide Cannister, $0002,$0300,$0000,$0000,$0000,$0002
PuzzleCombo= 2,1,Car-Jack Body, $0000,$0400,$4000,$8000,$4000,$0002
PuzzleCombo= 2,2,Handle, $0000,$0300,$4000,$8000,$
4000,$0002
PuzzleCombo= 8,1,Mine Detonator Body, $0008,$0400,$8000,$0000,$0000,$0002
PuzzleCombo= 8,2,Mine Position Data, $0004,$0280,$8000,$c000,$0000,$0002
Layer1= 56,72,8,16
LoadCamera= 62359,-4966,62296,63155,-4380,63208,3
ResetHUB= 27
Name= Citadel Gate
Horizon= ENABLED
Level= DATA\HIGHSTRT,102
```
Within the ```English.txt``` file you can expect to see the puzzle names and level names listed somewhere as ```STRINGS```:

```Nitrous Oxide Feeder
Car-Jack
Roof Key
Weapon Code Key
Mine Detonator
Valve Pipe
Nitrous Oxide Cannister
Car-Jack Body
Handle
Mine Detonator Body 
Mine Position Data
Citadel Gate
```
No matter where you have them, as long as they are there in the English.txt file then they are in the right place.

Now lets take a look at the Lua equivalent and then I will explain what each one means.

### Strings.Lua

```city = {
	"Citadel Gate", ---English
},
cjack = {
	"Car-Jack", ---English
},
roofK = {
	"Roof Key", ---English
},
code1 = {
	"Weapon Code Key", ---English
},
mine = {
	"Mine Detonator",  ---English
},
valve1 = {
	"Valve Pipe", 	---English
},
nitro2 = {
	"Nitrous Oxide Cannister",	---English
},
cjackb = {
	"Car-Jack Body",	---English
},
chandle = {
	"Handle",	---English
},
mine1 = {
	"Mine Detonator Body", ---English
},
```
### Gameflow.Lua

```
city = Level.new();
	city.nameKey = "city";
	city.scriptFile = "Scripts\\city.lua";
	city.ambientTrack = "102";
	city.levelFile = "Data\\city.ten";
	city.loadScreenFile = "Screens\\rome.jpg";
	city.horizon = true
	city.layer1 = Flow.SkyLayer.new(Color.new(56,72,8),16)
	city.farView = 20
		city.objects = {	
		InventoryItem.new(
			"nitro1", --Name in Strings.lua 
			InvID.PUZZLE_ITEM1, 
			0,--yOffset
			1, -- Scale
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			-1,
			ItemAction.USE
		),
		InventoryItem.new(
			"cjack", 
			InvID.PUZZLE_ITEM2, 
			-25, --yOffset 
			1, -- Scale
			Rotation.new(0, 0, 90),
			RotationAxis.Y,
			-1,
			ItemAction.USE
		),
		InventoryItem.new(
			"roofK", 
			InvID.PUZZLE_ITEM4, 
			0,
			1,
			Rotation.new(-45, 180, 90),
			RotationAxis.Y,
			-1,
			ItemAction.USE
		),
		InventoryItem.new(
			"code1", 
			InvID.PUZZLE_ITEM5, 
			50,
			1,
			Rotation.new(-90, 0, 90),
			RotationAxis.Y,
			2,
			ItemAction.USE
		),
		InventoryItem.new(
			"mine", 
			InvID.PUZZLE_ITEM8, 
			50,
			0.5,
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			2,
			ItemAction.USE
		),
		InventoryItem.new(
			"valve1", 
			InvID.PUZZLE_ITEM1_COMBO1, 
			50,
			0.5,
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			2,
			ItemAction.USE
		),
		InventoryItem.new(
			"ppillar", 
			InvID.PUZZLE_ITEM11, 
			0,--yOffset
			1, -- Scale
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			-1,
			ItemAction.USE
		),
		InventoryItem.new(
			"nitro2", 
			InvID.PUZZLE_ITEM1_COMBO2, 
			0,--yOffset
			1, -- Scale
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			-1,
			ItemAction.USE
		),
		InventoryItem.new(
			"cjackb", 
			InvID.PUZZLE_ITEM2_COMBO1, 
			0,--yOffset
			1, -- Scale
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			-1,
			ItemAction.USE
		),
		InventoryItem.new(
			"chandle", 
			InvID.PUZZLE_ITEM2_COMBO2, 
			0,--yOffset
			1, -- Scale
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			-1,
			ItemAction.USE
		),
		InventoryItem.new(
			"mine1", 
			InvID.PUZZLE_ITEM8_COMBO1, 
			0,--yOffset
			1, -- Scale
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			-1,
			ItemAction.USE
		),
		InventoryItem.new(
			"mine2", 
			InvID.PUZZLE_ITEM8_COMBO2, 
			0,--yOffset
			1, -- Scale
			Rotation.new(0, 0, 90),
			RotationAxis.Y,
			-1,
			ItemAction.USE
		),
		InventoryItem.new(
			"breast", 
			InvID.PICKUP_ITEM6, 
			0,--yOffset
			1, -- Scale
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			-1,
			ItemAction.EXAMINE
		),
		InventoryItem.new(
			"horuslg", 
			InvID.PICKUP_ITEM7, 
			0,--yOffset
			0.5, -- Scale
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			-1,
			ItemAction.EXAMINE
		),
		InventoryItem.new(
			"horusrg", 
			InvID.PICKUP_ITEM8, 
			0,--yOffset
			0.5, -- Scale
			Rotation.new(0, 0, 0),
			RotationAxis.Y,
			-1,
			ItemAction.EXAMINE
		),
		InventoryItem.new(
			"horuslga", 
			InvID.PICKUP_ITEM9, 
			0,--yOffset
			0.5, -- Scale
			Rotation.new(0, 0, 90),
			RotationAxis.Y,
			-1,
			ItemAction.EXAMINE
		),
		InventoryItem.new(
			"horusrga", 
			InvID.PICKUP_ITEM10, 
			0,--yOffset
			0.5, -- Scale
			Rotation.new(0, 0, 90),
			RotationAxis.Y,
			-1,
			ItemAction.EXAMINE
		),
```
I know that was a lot to take in so let me break down each line to from their TRLE to Lua equivalents.

| TRLE File   | Lua File | 
| ----------- | ----------- |
| ```[Level]``` | ```city.nameKey = "city";``` | 

This is the first line that goes into creating a new level. It is telling the engine that you want a new level, called the name of the level you want to create 

| TRLE File   | Lua File | 
| ----------- | ----------- |
| ```[Level]``` | ```city.nameKey = "city";``` | 












<a name="2"></a>
# 2. Obelisk Puzzle

In TR4, Lara can use three turn switches to rotate obelisks to point toward an object she wishes to attain. In TEN, the hardcoded behavior for these objects was removed - instead you can use LUA to create a variation of this puzzle that suits your needs.

Tip: An easy way to get the correct positions or rotations to reference in your script is to load your level with the object in the appropriate spot, then using the print() command. For example `print(object:GetRotation())` will give you the current rotation of `object`.

In this example, we "disable" the pulley by shifting it down so Lara can't use it. It won't be set to its rightful position until Lara gets the obelisks in the correct position.
The level needs the following objects and LUA names:
* Three turnswitches: turn_switch_a, turn_switch_b, turn_switch_c
* Three obelisks: obelisk_a, obelisk_b, obelisk_c
* One pulley: pulley

To solve the puzzle with this code:
* obelisk_a needs to face east
* obelisk_b needs to face west
* obelisk_c needs to face south
```
local Util = require("Util")
Util.ShortenTENCalls()

--this boolean prevents pulley raising in OnControlPhase from happening more than once
puzzleSolved = false

--at the start, lower pulley into the ground to "disable" it
LevelFuncs.OnStart = function ()
    local pulley = GetMoveableByName("pulley")
	local pos = pulley:GetPosition()
        pos.y = pos.y + 500
        print(pos.y)
    pulley:SetPosition(pos)
end


--oncontrolphase executes every frame. check for changes in turn switch rotation here
LevelFuncs.OnControlPhase = function()
    --get objects
    local switchA = GetMoveableByName("turn_switch_a")
    local switchB = GetMoveableByName("turn_switch_b")
    local switchC = GetMoveableByName("turn_switch_c")
    local obeliskA = GetMoveableByName("obelisk_a")
    local obeliskB = GetMoveableByName("obelisk_b")
    local obeliskC = GetMoveableByName("obelisk_c")
    local pulley = GetMoveableByName("pulley")
    --make obelisk rotation match turn switch rotation
    obeliskA:SetRotation(Rotation.new(0, switchA:GetRotation().y, 0))
    obeliskB:SetRotation(Rotation.new(0, switchB:GetRotation().y, 0))
    obeliskC:SetRotation(Rotation.new(0, switchC:GetRotation().y, 0))
    --check of obelisks are in correct orientations, raise pulley back up to allow player to use it
    --Rotation angles can be positive or negative in TEN, so multiple checks are included.
    if puzzleSolved == false and (obeliskA:GetRotation().y == 0 or obeliskA:GetRotation().y == 360) and (obeliskB:GetRotation().y == 180 or obeliskB:GetRotation().y == -180) and (obeliskC:GetRotation().y == 90 or obeliskC:GetRotation().y == -270) then
        puzzleSolved = true
        local pos = pulley:GetPosition()
        pos.y = pos.y - 500
        print(pos.y)
        pulley:SetPosition(pos)
    end
end
```
<a name="3"></a>
# 3.  Sequence Switch Puzzle

In TR4, Lara finds three switches that open different doors based on the order she pressed them in. As with above, you can use LUA to reconstruct this kind of puzzle in TEN according to your needs.

In this example, three basic wall switches are used. After Lara pulls them all down, the code checks what sequence was used, and whether that opens one of the three doors. In any case the switches are destroyed + recreated in order to be usable again. (Without legacy triggers, switches can't reset themselves normally.)
The level needs the following objects and LUA names:
* Three doors: door_abc, door_acb, door_bca
* Three switches: switch_a, switch_b, switch_c

```
local Util = require("Util")
Util.ShortenTENCalls()

--keep track of order of switches in this array
--the goal is: switches[1] stores the first switch pulled, switches[2] stores the second switch pulled, and so on.
switches = {}

--this variable represents the next index that will be modified in the array. 
--Standard convention for Lua is to start with index 1, not 0.
i = 1

--keep track of switch status so we can detect changes: false = pulled up, true = pulled down
switchAStatus = false
switchBStatus = false
switchCStatus = false

--these variables will remember the starting positions of the switches
positions = {}
rotations = {}
roomNumber = 0

--remember those starting positions using the OnStart function
LevelFuncs.OnStart = function()
    local switchA = GetMoveableByName("switch_a")
    local switchB = GetMoveableByName("switch_b")
    local switchC = GetMoveableByName("switch_c")
    positions[1] = switchA:GetPosition()
    positions[2] = switchB:GetPosition()
    positions[3] = switchC:GetPosition()
    rotations[1] = switchA:GetRotation()
    rotations[2] = switchB:GetRotation()
    rotations[3] = switchC:GetRotation()
    roomNumber = switchC:GetRoom()
end

--oncontrolphase executes every frame. check for changes in switch animations here.
--for the wall switch animations: 0 is pulled up, 1 is pulled down
LevelFuncs.OnControlPhase = function(delta)
    --get switch objects
    local switchA = GetMoveableByName("switch_a")
    local switchB = GetMoveableByName("switch_b")
    local switchC = GetMoveableByName("switch_c")
    --first check if all three switches have been pulled (i == 4 means switches array has three elements)
    if i == 4 then
        --open the corresponding door (if any) based on order of switches pulled
        if switches[1] == 'a' and switches[2] == 'b' and switches[3] == 'c' then
            local door = GetMoveableByName("door_abc")
            door:Enable()
        end
        if switches[1] == 'a' and switches[2] == 'c' and switches[3] == 'b' then
            local door = GetMoveableByName("door_acb")
            door:Enable()
        end
        if switches[1] == 'b' and switches[2] == 'c' and switches[3] == 'a' then
            local door = GetMoveableByName("door_bca")
            door:Enable()
        end
        --reset switches + variables
        switches = {}
        i = 1
        switchAStatus = false
        switchBStatus = false
        switchCStatus = false
        switchA:Destroy()
        switchB:Destroy()
        switchC:Destroy()
        Moveable.new(ObjID.SWITCH_TYPE1, "switch_a", positions[1], rotations[1], roomNumber, 0, 0, 0, 0, {0,0,0,0,0,0})
        Moveable.new(ObjID.SWITCH_TYPE1, "switch_b", positions[2], rotations[2], roomNumber, 0, 0, 0, 0, {0,0,0,0,0,0})
        Moveable.new(ObjID.SWITCH_TYPE1, "switch_c", positions[3], rotations[3], roomNumber, 0, 0, 0, 0, {0,0,0,0,0,0})
    else
        --otherwise, see if a switch is pulled down and thus it is ready to be stored in our array
        if switchA:GetAnim() == 1 and switchAStatus == false then
            switches[i] = 'a'
            switchAStatus = true
            i = i + 1
        end
        if switchB:GetAnim() == 1 and switchBStatus == false then
            switches[i] = 'b'
            switchBStatus = true
            i = i + 1
        end
        if switchC:GetAnim() == 1 and switchCStatus == false then
            switches[i] = 'c'
            switchCStatus = true
            i = i + 1
        end
    end
end
```
<a name="4"></a>
# 4. Infinite Enemy Random Respawn

In this example, we demonstrate the use of a callback function that is used for when a baddy is killed. This script creates a new enemy when the previous one is killed, and will keep doing so indefinitely. The new enemy is randomly spawned between three locations, which are represented by camera targets. (We are using camera targets only because they are a simple object that appears invisible during the game.)

The level needs the following objects and LUA names:
* A GOON2 enemy: baddy1
* Three camera targets: camera_target_1, camera_target_2, camera_target_3

```
local Util = require("Util")
Util.ShortenTENCalls()

--index for current baddy
i = 1
LevelFuncs.OnStart = function()
    local baddy = GetMoveableByName("baddy1")
    baddy:SetOnKilled("OnBaddyKilled")
    baddy:Enable()
end
LevelFuncs.OnBaddyKilled = function()
       --add 1 to our baddy index
       i = i + 1
        --randomly pick a camera target to spawn baddy at
        local cameraTargetIndex = math.random(1, 3)
        local cameraTarget = GetMoveableByName("camera_target_"..cameraTargetIndex)
        --spawn baddy at camera target's location. Don't forget to assign the OnKilled event to this one too.
		local newBaddy = Moveable.new(ObjID.GOON2, "baddy"..i, cameraTarget:GetPosition(), cameraTarget:GetRotation(), cameraTarget:GetRoom(), 0, 0, 100, 0, {0,0,0,0,0,0})
        newBaddy:SetOnKilled("OnBaddyKilled")
        newBaddy:Enable()
end
```