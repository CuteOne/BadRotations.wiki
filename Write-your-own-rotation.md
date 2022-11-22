We're going to go over some basics on how to make your very own rotation and have it up and running in no-time.

## Preparation
Although technically you can write your whole rotation in Notepad i have some suggestions for you to make your life easier. Get at least Notepad++ or better yet Visual Studio Code. Both are free and have a lot of features that will make your life easier. I will be using Visual Studio Code for this guide. You can download it here: [VS Code Download](https://code.visualstudio.com/download)

It's also strongly recommended to get at least these 2 Addons:
 - [BugSack](https://www.curseforge.com/wow/addons/bugsack)
 - [Buggrabber](https://www.curseforge.com/wow/addons/bug-grabber)

The following Addons are personal recommendations:
 - [Details](https://www.curseforge.com/wow/addons/details)

You can set up Details! Streamer mode and itll show you a window with your casts (technically BR can do that but i prefer Details)

## Extensions
There are some very useful extensions when coding a wow rotation. In Visual Studio Code on the left side you have a menu. Click on the Extensions icon and search for the following extensions: Lua / Lua Auto End / WoW Api. Install them and you're good to go.

## LUA (in World of Warcraft)
LUA is the language that is used in World of Warcraft. If you want to learn more about LUA you can check out this website: [Lua](https://www.lua.org/pil/contents.html). 

**Also remember that LUA is interpreted from top to bottom and left to right.**

And just some other things to note about coding in general:

 - Use spaces in your rotation file when starting out. Make everything you code easy for yourself to understand and read.
 - Use comments to explain what you are doing. This will help you and others understand your rotation better. You can use -- for single line comments and --[[ for multi line comments. Use them extensively.

    ![](https://i.imgur.com/M0Tm2rr.png)

 - When you write your rotation you can just /reload in game and it will reload your changes. Especially useful when you changed alot of stuff and it broke your rotation and you need to figure out what went wrong.
 - for BR purposes we try to stick to camelCase for variables/functions/spells. This is not a rule but it is a good practice to follow. Means no spaces and the first letter of every word is capitalized. Example: myVariableName

    ![camelCase](https://i.imgur.com/NgJJppp.png)
 - While LUA itself is updated every now and then wow is only using LUA 5.1 so you can't use any functions that are not in LUA 5.1. Not really a problem but something to keep in mind.
 - Keep a keen eye on your commas and brackets and make sure you close your statements properly. LUA is very picky about that and will throw errors if you don't.

# Sample Rotation File

# Spells.lua
![](https://i.imgur.com/nRByILD.png)
 
A little more on Spells.lua:
 On the Top level there are the **class tables** but there is also a **shared table** for all **classes**. Thats where spells go that ALL classes share e.g. AutoAttack etc.
 Within each **class table** there are **spec tables** and below those is **another shared table** but this time its for all spell IDs that the **CLASS shares between specs**. If one spec within that class does not have an ability it does not go here.
 And finally **each class table** and each **spec table** are subtabled by the type of spell (Is it an ability or a buff or a debuff). Please note that an ability can have IDs in different subtables. E.g. in the example bwlow dancingRuneWeapon is an **ability** that you can cast as Blood but it also gives you a **buff** with a different ID.

![](https://i.imgur.com/Kt6qxLU.png)