In the following the setup of the _Server_ is explained. This guide refers to the newest `Release`.
## Download
The _Server_ can be downloaded [here](https://www.github.com/seternate/lanpartymanager/releases). Please make sure to use the **latest** `Release`.
## Settings
After downloading the latest `Release` there are some settings that can be changed. For more information read the [Server Settings](/seternate/lanpartymanager/wiki/Server-Settings) section.
## Adding games
### Gamefiles
The gamefiles are provided as a packed archive file like `.7z`. Before packing the gamefiles make sure that the **installed version** of the games are used. If the installed version is available pack the whole gamefolder as one archive. Do this for every game and copy the packed gamefiles into a directory of your choice. Now your gamefiles are ready to be downloaded. 
### `.properties`-file
To add a game to the _Servers_ gamelist a `.properties`-file have to be provided for each game. Create a new `.properties`-file with the template of `dummy.properties` within the `games` folder. The new `.properties`-file can be named anything, but to find the file in a growing library fast and easy, name it like the packed gamefile. After the file is created enter all information for the game in the `.properties`-file. More information about the fields can be found at the [Game Properties File](/seternate/lanpartymanager/wiki/Game-Properties-File) section. Also there are a bunch of examples provided under [Game Properties File Examples](/seternate/lanpartymanager/wiki/Game-Properties-File-Examples).
### Covers
If the covers of the games should be available through the _Server_ instead of a web-URL a new folder within the gamefiles folder must be created. Name this new folder `images` and copy all covers to this directory. The cover files have to be named like the [`name`](/seternate/lanpartymanager/wiki/Game-Properties-File#name) field in the `.properties`-file of the game. The aspect ratio of the covers should be like a normal cover to ensure the display style within the [Clients application](/seternate/lanpartymanager/wiki/Client-Usage#Main).
### Icons
To add icons for the games to be shown under the [Friendslist](/seternate/lanpartymanager/wiki/Client-Usage#Friendslist) of the _Clients_ application the icons have to be copied to the same folder as the [Covers](#Covers). The icon files have to named like the `Covers` with the suffix `_icon`.