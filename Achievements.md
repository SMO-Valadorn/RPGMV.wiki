# Achievements
In order to use this plugin it's required **RPGMaker 1.6.1** or above


## Achievenator and Editor Activation
This is the window where you can select which editor you wanna use right now, here's a quick guide to activate it.

 * First activate the "In-Game Editor" parameter;

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/In_Game_Editor_Param.png)

 * Start a playtest session;
 * Open the achievements menu;
 * Click on the green button with an E on it, or just press E on your keyboard;

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/E_Button_desc.png)

This will open the Achievenator, from where any editor may be opened, just click on a button or press the number drawn on it to open that editor.  

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/Achievenator.png)

## Achievement Editor
Add/Remove/Edit your achievements!

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/Achievement_Editor_init.png)

This editor is divided in three parts, the left menu, the right menu and the top menu.

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/Achievement_Editor_menus.png)

### Left menu
On the left menu, from the top we have the Sort Button, the New Achievement Button and the Achievements List.

The Sort Button defines the order of the achievements on the Achievements List, you may choose to sort them by their IDs, names (A-z), categories or by their visibility;

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/SortButton.png)

Next is the New Achievement Button, it creates a new achievement at the bottom of the list;

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/NewAchievementButton.png)

The last item of the left menu is the Achievements List, that's a list of all the achievements you've created so far.  
If this is the first time you playtest with the editor enabled your achievements will be imported from the plugin parameter "Achievements Data", but from now on that data will be saved in data/AchievsData.json and you'll only be able to edit it through the in-game editor, editing the "Achievements Data" parameter will have no effect unless you deactivate the "In-Game Editor" parameter.

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/AchievementsList.png)

### Right menu
This is where all the achievements' data will be edited (like the achievement's name, categories, icons, requirements, etc), some buttons will open another window, where you can select images and icons, these new windows will be explained later on this tutorial;

While editing the **Requirements (Req)** and the **Rewards (Rew)** the right menu changes and you'll be seeing a list of Req/Rew for you to choose from, you can also just create a new one with the button right above that list. After selecting an item, you'll see a list of types (item, gold, playtime, etc), the selected type will define the following options.

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/ReqList.png)

**Basic setup** - Let's say you are editing a requirement and you've selected the type "Gold", you'll see "This requirement will be met once the Party's gold is [comparison] [value]" where [comparison] and [value] are values that you'll select.

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/ReqBasicSetup.png)

**Advanced setup** - This part is optional as it takes use of JavaScript. If you change anything on this section the selected type will automatically change to "Custom" (only for requirements, that doesn't happen for Advanced rewards).

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/ReqAdvancedSetup.png)

**Alias** - Here you can basically change that Req/Rew's name, the way it's displayed for the user. Every Req/Rew has a default value for the alias, but if you want to change it, there are some text codes you can use:

For rewards:
 * **\<ItemName\>** -> Replaced by that reward item's name, like "Basic Sword";
 * **\<Amount\>** -> Replaced by the amount of that item that the player will gain;

For requirements:
 * **\<CurrentValue\>** -> Replaced by that requirement's current value;
 * **\<RequiredValue\>** -> Replaced by that requirement's required value;
You can see which value those commands represent by looking at the Advanced entries;
  
The Alias also gives you the options to change that Req/Rew's icon, some Req/Rew types have a default icon, like Gold or Armor.

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/ReqAlias.png)

### Top menu
After editing something, this is where you'll save your changes, from the left we have the Save Button, the Changes Button and the Settings Button.

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/TopMenu.png)

The Save Button saves all your changes in data/AchievsData.json, it'll only be active if you changed something recently and didn't save it yet. Alternatively, you can press `CTRL + S` to save you changes just like if you clicked on this button.

The Changes Button shows a new screen where you can see all the changes you've made since the last time you saved, there's also a button for you to save on that screen.

The Settings Button shows another screen where you can edit some options for the editor. This is still under development so the button is deactivated.

## Category Editor
 **Comming Soon**

## Menu Editor
 **Comming Soon**

## Data Selector Windows
### Color Selector
This window creates a basic color selector where you can see the R, G, B and the Hexadecimal colors, you can also change the selected color's transparency. The "Window" button gets the colors on the image on img/system/Window.png and displays them for you.

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/ColorSelector.png)

### Image Selector
Allows you to select PNG images from a specific folder, the path to this folder is shown next to the window's title.

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/ImageSelector.png)

### Icon Selector
Loads the image on img/system/IconSet.png and allows you to choose an icon through it.

![](https://github.com/SMO-Valadorn/hello-world/blob/master/Images/Achievements/IconSelector.png)

## Tips and Shortcuts
* Hover a button with the cursor for a little more than 1 second you'll see a description around it;
* You may click and drag any window;
* You may press `CTRL + S` to save your changes in any editor;
* When an achievement/category is selected you may press `DELETE` to delete it, it'll take you to the "Confirm" menu;
* On the "Confirm" menu you can press `ENTER` to confirm or `ESC` to cancel your action;
* On the Menu Editor, press `H` to hide the editor and you'll still be able to change the window selector's modes by pressing `1`,`2` or `3`;
* You may `double-click` an image's name on the Image Selector or an icon on the Icon Selector to select them, or just press `ENTER` when an icon is already selected;
* After you selected the HUE, the Lightness or the Transparency selectors on the Color Selector you may use the `arrow keys` to move them and select new colors. You may also use `PAGE UP` and `PAGE DOWN` to move it faster;