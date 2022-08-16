# Lua API Documentation

## Warning! This documentation is VERY unfinished, you will probably have to look in the source code of Leather Engine to find everything you can do for the moment.

## Basic Types
```lua
-- Int
-- Any number that isn't a decimal

-- Float
-- A number

-- Boolean (Bool for short)
true or false

-- String
"A string of characters! :D"
```

## Blocked Classes / Functions

- os (allows access to the operating system, which can also be dangerous)
- require (allows other libraries which can be dangerous to be accessed)

## Global Variables

### Song Information

```lua
-- String representation of the current song's difficulty (v0.4.1+)
-- Int representation of the current song's difficulty (from 0-2) (Legacy)
difficulty
```
```lua
-- Current BPM used by the Conductor class (equal to songBpm)
bpm or songBpm
```
```lua
-- The key count of the song (enemy key count if player key count is different).
keyCount
```
```lua
-- The key count of the song's player side (useful in songs with 2 different key count numbers).
playerKeyCount
```
```lua
-- The speed variable for the current song (the song's scroll speed).
scrollspeed
```
```lua
-- Int representation of the current beat of the song.
curBeat
```
```lua
-- Int representation of the current step of the song.
curStep
```
```lua
-- Float representation of the time between each step of the song (in milliseconds!)
crochet
```

### Player Settings

```lua
-- Boolean representation of whether you have botplay on or off
bot
```
```lua
-- Boolean representation of whether you have no death on or off
noDeath
```
```lua
-- Boolean representation of whether you have downscroll on or off
downscrollBool
```
```lua
-- Boolean representation of whether you have middlescroll on or off
middlescroll
```
```lua
-- Boolean representation of whether you have flashingLights on or off (equal to flashing)
flashingLights or flashing
```
```lua
-- (Is always true because there is currently no setting for distractions in-game)
distractions
```
```lua
-- Boolean representation of whether you have animatedBackgrounds on or off
animatedBackgrounds
```
```lua
-- Current framerate cap.
fpsCap
```
```lua
-- Boolean representation of whether you have cameraZooms on or off
cameraZooms
```

### Deprecated
```lua
-- Int representation of whether you have downscroll on or off (Deprecated)
downscroll
```