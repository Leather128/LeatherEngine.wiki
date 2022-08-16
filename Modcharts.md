# Lua API Documentation

## Warning! This documentation is VERY unfinished, you will probably have to look in the source code of Leather Engine to find everything you can do for the moment.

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