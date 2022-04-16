# Modchart Docs

## WARNING: THIS IS VERY UNFINISHED AND DOESN'T MENTION A LOT OF STUFF

## Global Variables (keep in mind that stuff that is a bool (aka true or false) might be kinda broken for compatiblity reasons)

`difficulty` - Integer representing the difficulty (v0.4.0.3 or lower) | String that is the difficulty name (v0.4.1+)

`bpm` - Song BPM

`keyCount` - Song Keycount

`scrollspeed` - Song Scrollspeed (not affected by player chosen scroll speed)

`fpsCap` - Player's FPS Cap (and no u can't actually change it lol)

`downscroll` - Whether or not the player has downscroll on (1 or 0)

`downscrollBool` - Whether or not the player has downscroll on (true or false) (v0.4.1+)

`cameraZooms` - Player's Camera Bounce Setting

`curStep` - Current step in the song.

`curBeat` - Current beat in the song.

`crochet` - Amount of time between each song step (multiply by 4 to get time between each beat)

`safeZoneOffset` - Current safe zone offset (default is 166 ms because by default 10 safe frames are used)

`showOnlyStrums` - Pretty self explanatory, but just so you know, when it says strums it means the gray static notes.

`strumLine1Visible` - Opponent Strums are visible?

`strumLine2Visible` - Player Strums are visible?

`screenWidth` - Display Width

`screenHeight` - Display Height

`windowWidth` - 1280

`windowHeight` - 720

`mustHit` - Current section is must hit?

`strumLineY` - Initial Strumline Y Position

`inReplay` - Is the player in a replay?

`animatedBackgrounds` - Whether the player has animated backgrounds on.

`characterPlayingAs` - An Integer representing the side that is being played (0 = BF, 1 = Opponent, -1 = Both (unused))

## Functions

### Sprites

```haxe
makeSprite(id:String, filename:String, x:Float, y:Float, size:Float)
```
Makes a sprite with specified parameters.

```haxe
makeAnimatedSprite(id:String, filename:String, x:Float, y:Float, size:Float)
```
Makes an animated (XML) sprite with specified parameters.

```haxe
makeDancingSprite(id:String, filename:String, x:Float, y:Float, size:Float, ?oneDanceAnimation:Bool, ?antialiasing:Bool)
```
Makes a dancing sprite (like week 4 background dancer) with specified parameters (also oneDanceAnimation defines if it uses `idle` or `danceLeft` and `danceRight`)

```haxe
destroySprite(id:String)
```
Destroys specified sprite.

```haxe
getIsColliding(sprite1Name:String, sprite2Name:String)
```
Returns if two sprites are overlapping (not tested so may not be working, if you use this and it's broken report it to issues).

### REMINDER: All sprite images have to be located in the images folder (usually also inside your mod's folder) or else they don't load.

## Properties

```haxe
getProperty(property:String)
```
Returns the value of a variable from PlayState.

```haxe
setProperty(object:String, property:String, value:Dynamic)
```
Sets value of variable from PlayState

## Window Functions

```haxe
setWindowPos(x:Int, y:Int)
```
Sets the window position on the screen.

```haxe
getWindowX()
```
Gets the current window x position.

```haxe
getWindowY()
```
Gets the current window y position.

```haxe
getCenteredWindowX()
```
Gets the current window x position but centered on the screen.

```haxe
getCenteredWindowY()
```
Gets the current window y position but centered on the screen.

```haxe
resizeWindow(width:Int, height:Int)
```
Sets the window size in pixels.