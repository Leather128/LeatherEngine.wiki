# Mod Setup

## Creating the mod folder

First you must create a new mod folder in the `mods` folder inside the game's main directory *(the one with the .exe in it!)*.

You could do this part manually, but it's usually faster to copy-paste the Mod Template that comes with the engine that's inside the `mods` folder itself.

![Files Before](https://user-images.githubusercontent.com/81660872/139323231-3b34c198-2b82-4141-b1a2-0b102a407796.png)

![Files After](https://user-images.githubusercontent.com/81660872/139323354-4eb9781d-1c7e-407d-a5b2-5661a3f2e29a.png)

## In-Game Mod Information

The information of the mod (name, icon, etc) is stored in two files in the mod folder, `_polymod_meta.json` and `_polymod_icon.png`.

In `_polymod_meta.json` you can define things like the mod name, authors, etc.

![_polymod_meta.json](https://user-images.githubusercontent.com/81660872/139323679-e7216bb6-760d-4906-bb6f-43fe2c81c6db.png)

The `_polymod_icon.png` is just a simple PNG file. Just remember that whatever image it is, will always be squished into 150x150 resolution, so it's recommended to at least make it a 1:1 aspect ratio.

After you've done all that? Your mod is setup for changing! Just enable it in-game and you can access anything you add to it!