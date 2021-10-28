# Adding a Song

## Audio Files

To add song files into your mod, create a folder named `songs` in the main mod directory (the one with your `_polymod_meta.json` in it).

![Songs Folder](https://user-images.githubusercontent.com/81660872/139325453-5140de9a-1e3d-43ed-a75f-9916ca39cb34.png)

Then create a folder with the name of your song in ALL LOWERCASE (can have special characters) inside of the `songs` folder.

![Song Folder](https://user-images.githubusercontent.com/81660872/139325532-0f068a6e-f15f-44a9-9f3a-f3f8ce4c6544.png)

After that, just add an `Inst.ogg` (and most of the time, a `Voices.ogg` as well) to the `[SONG NAME]` folder that you just created.

![Inst.ogg & Voices.ogg](https://user-images.githubusercontent.com/81660872/139325666-8737f94c-0690-4b19-8490-226fb1be81e8.png)

## Charts

To add a chart for the song into the game, create a folder named `data` in the main mod directory.

Then create another folder inside of the `data` folder named `song data`, then inside that folder, create a folder that has the same name as your `[SONG NAME]` folder.

It should look something like this:

![Song Data Thingy](https://user-images.githubusercontent.com/81660872/139326194-2074f5b0-4cbf-4f3a-ad8b-d31f944c6541.png)

Then inside that folder? Just put the .json charts of your song.

![Charts](https://user-images.githubusercontent.com/81660872/139326326-0c19e317-01db-429c-adad-b30a80fdb9c1.png)

You don't need all difficulties, but any difficulty that isn't normal mode has an `-[insert lowercase difficulty name here]` at the end of it's name before the `.json`.

## [Adding the song to Freeplay](https://github.com/Leather128/LeatherEngine/wiki/Adding-a-Song-to-Freeplay)
## [Adding the song to Story Mode](https://github.com/Leather128/LeatherEngine/wiki/Creating-Weeks)