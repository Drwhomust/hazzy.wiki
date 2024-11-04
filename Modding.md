# some info
Hazzy is open for modders. You can mod the game how ever you want! want to make a another fan game using hazzy's code. Feel free to, just as long you give proper credit (Like crediting Drwhomust, Toby Fox, KP team, dragonsnow, etc) You are able to use game for mods or your own game.

There are some ground rules tho, these ground rules apply if you are going to make a mod or a fan game using hazzy's code

* Give proper credit
* No NSFW or sexual type of mods or fan games
* No stealing KP team assest's
* don't make everything you "make" yours and not credit anyone

> If you get caught making breaking the rules the game will be taken down by either the KP team (they enforce similar rules on their copyright) or by Drwhomust

Now that is out of the way, lets get started

# Opening the project in RPGMaker
The game uses RPGMaker MV, you can get it [here on steam](https://store.steampowered.com/app/363890/RPG_Maker_MV/) or on [RPGMaker's website](https://www.rpgmakerweb.com/products/rpg-maker-mv)

Now, with the software downloaded here is what you need to do.

1. Create a new project
2. Click on the tab "Game" and then "Open folder"
3. find `Game.rpgproject` and copy it to a safe place
4. Go to your copy of hazzy and open the folder `www`
5. go to your safe place and move the `Game.rpgproject` to the `www` folder of the copy of hazzy
6. Go back to RPGMaker and click on "Open Project"
7. In the window find the `Game.rpgproject` you moved and open it with RPGMaker
8. RPGMaker should be able to open it up and you will be able to mod the game from there

> MacOS users, You need to go to `Game.app` right click and click "Show contents" in order to find the `www` folder

# Editing the custom code
To edit the custom code you first need the following:

* [Node.js](https://nodejs.org/en/download/)
* [.NET (sdks)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
* [.NET (runtime)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
* [Git](https://git-scm.com/) or if you prefer a gui [Github Desktop](https://desktop.github.com/download/)
* And a code Editor (I recommend [VS code](https://code.visualstudio.com/))

once you have all of them downloaded do the following

1. Open up the terminal and run `git clone https://github.com/nightcrawcode/hazzy.git`
> If you are using GitHub desktop click on the + and "Clone repository" then from URL and paste in this link `https://github.com/nightcrawcode/hazzy.git`
2. In the files of the Repository you just cloned open up the folder called "code" from there, there should be all the custom JS and C# code to all your needs.