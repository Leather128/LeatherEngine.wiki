# # Creating Weeks

## Week Setup

To create a new week, you must first create a new folder in the mod's main directory called `data`.

Then create another folder inside it called `week data`.

## Adding Assets

To add the week assets (difficulties, menu character sprites, actual week sprites), first create a folder named `images` in the mod directory.

Then create another folder in it called `campaign menu`.

### Custom Weeks

Create a folder called `weeks` in the `campaign menu` folder. Then add another folder for your week's `pathName` property (by default is `default`) in it.

Inside this folder you can put PNG images of all of your weeks as they appear in-game. It will look something like this when done.

![Weeks Folder](https://user-images.githubusercontent.com/81660872/139332106-a7e0de3a-99c4-4d0e-acdb-12e324eb01c7.png)

### Custom Difficulties

Create a folder called `difficulties` in the `campaign menu` folder. You *can* add another folder in that folder to organize things, but it is not required.

Put PNG files of all your difficulties as they will appear in game inside the folder, and it should look like this:

![Difficulty PNGS](https://user-images.githubusercontent.com/81660872/139332431-689c4dde-2a22-42f9-a9a5-f760d119d81c.png)

### Custom Menu Characters

Create a folder called `characters` in the `campaign menu` folder. You *can* add another folder in that folder to organize things, but it is not required.

Then just put PNG and XML files according to the characters you want to add.

It will look something like this when done:

![Story Menu Character Sprites](https://user-images.githubusercontent.com/81660872/139332618-f29363b0-97d5-4066-8e96-993344872d9c.png)

## Creating Menu Characters

First create a new folder in the `data` folder in your mod's main directory named `menu character data`.

Then inside it, create a .json with the name you want to use for your character (this is the name you'd use in your week's .json file).

Obviously, you can make this file from scratch, but a smarter solution is to copy-paste a pre-existing one (I chose the dad's).

This is what it looks like:

![JSON of Menu Character](https://user-images.githubusercontent.com/81660872/139331418-b569ada7-e9f7-4ecf-b8f5-a30a52b3cee6.png)

All these properties are pretty self explanatory with their names, so I won't go into detail on what each of them do.

## Creating the Week JSON

### File Creation

You could create the .json for the week yourself, but a faster way is to just copy-paste the `original_weeks.json` file from (in base assets) `data/week data/` into the `week data` folder in the mod.

![Original Thingy](https://user-images.githubusercontent.com/81660872/139328897-bffa514f-4f4a-4586-a9a5-cc4c4801ab2d.png)

![New](https://user-images.githubusercontent.com/81660872/139329002-843c776a-9b4a-4a9a-a857-081a934537b4.png)

Rename your new week's .json to something other than `original_weeks`, and then open it.

In this file you'll see a lot of things, it is recommended you delete all the weeks except one so that it's easier to manage.

![Before Trim](https://user-images.githubusercontent.com/81660872/139329250-b666882e-ab8d-4c9f-a02b-e036120b9443.png) ![After Trim](https://user-images.githubusercontent.com/81660872/139329336-52b3dd93-fc98-4f1b-a3a9-5483fa41afa0.png)

### Properties

Change the property `groupName` to change the text that appears when selecting your weeks (because they are separated into groups).

![In JSON](https://user-images.githubusercontent.com/81660872/139329854-d547c03e-f042-4b26-93ad-607cd74d91d3.png)

![In Game](https://user-images.githubusercontent.com/81660872/139329917-681fc0eb-355e-4739-b01d-e0ee3a8501f3.png)

Change the `songs` property in any week in the json to change what songs (WITH EXACT SAME NAME AS THE CHART AND AUDIO FILES) there are (separated by commas).

![Week Property](https://user-images.githubusercontent.com/81660872/139330170-0059ad19-4d6f-47d9-9356-1ae3abe879ce.png)

Change the `imagePath` property of any week to change what image the game looks for, for the week.

![imagePath](https://user-images.githubusercontent.com/81660872/139330335-62e22d9e-5d1b-4918-ac8e-ba05fdca60bc.png)

![In Game](https://user-images.githubusercontent.com/81660872/139330386-f649c8dc-a95a-4f05-a8a7-34cd7f9b4490.png)

Difficulties are formatted as: `[DIFFICULTY NAME IN CHART NAME HERE], [PATH TO DIFFICULTY SPRITE]`

![Difficulties](https://user-images.githubusercontent.com/81660872/139330448-a28641a8-3f5e-49ce-b5a7-f14340027e9d.png)

Changing one of the three character names in the `characters` property of a week, changes what json the game gets (from data/menu character data/) for the character information (with "" being invisible).

![Characters](https://user-images.githubusercontent.com/81660872/139330684-0e79a548-ff31-4c1d-9773-1df23f673f3b.png)

The `weekTitle` property changes the text that appears in the top right when selecting the week.

![Week Title Example](https://user-images.githubusercontent.com/81660872/139331010-ddbd1eda-b9cb-4c9a-a831-395d0751b616.png)

## Last Step

Add a folder named `_append` to your mod's directory, then inside that folder add another folder named `data`.

Inside the `data` folder in `_append` add a file named `storyWeekList.txt` (CASE SENSITIVE) and just add the name of each set of weeks you made (the JSONs in data/week data/) as a new line (without the .json at the end).

And now it's in the Story Menu! (Press E & Q to navigate the groups).

![Finished Week](https://user-images.githubusercontent.com/81660872/139333619-59c7f013-60b1-4991-a41c-9945129d1079.png)

## [Adding the week to Freeplay](https://github.com/Leather128/LeatherEngine/wiki/Adding-a-Song-to-Freeplay)