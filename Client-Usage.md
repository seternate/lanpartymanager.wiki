In the following all windows and functionalities of the _Client_ application is discribed.
## Splashscreen
[[images/splashscreen.PNG]]<p>
The Splashscreens pops up on **every start**. The Application **waits** until the _Client_ **connected once** with the _`Server`_ and all resources are loaded. It is shown at least **3 seconds**. If the application **stops** at the splashscreen something with the _Client-Server_ **connection is wrong**. For **further information** the **logs** and the [FAQ](FAQ) can be used. 
## Login
[[images/login_window.PNG]]<p>
On **every start** the login window shows up. The **username** and the **gamepath** for the downloads can be changed. To open the main window hit `Finish`.
## Main
### Overview
[[images/main_window_overlay.PNG]]<p>
At the **top** of the window the **local** `ip-address` of the _Client_ is shown. The main window shows **all available games**. The `covers` of the games are either served by the _Server_ or the _Web_. To see all games the window can be **scrolled** down and up. If the mouse is over a game, the **gameoverlay pops up** like at the top middle game. <br>
At the **bottom right** are the [**Settings**](#Settings), [**Friendslist**](#Friendslist), [**Food-Ordering**](Food-Ordering) and [**Serverbrowser**](#Serverbrowser), which can be opened.<br>
At the **bottom left** the _Clients_ **status** is shown. 
### Overlay
[[images/main_window_download.png]]<p>
**The first line** represents the **name of the game** and the **second line** the **version** available on the _Server_. If the second line is empty no version information can be determined. <br>
**The first icon** starts the game.<br>
**The second icon** starts the **download and extraction** of the game. While the download is running the progress and downloadspeed are shown next to the icon. **To stop** the download press the icon again. After the game is downloaded the extraction progress is shown. This can be stopped too.<br>
**The third icon** opens the games `.exe` within the explorer, if the game is downloaded allready.<br>
**The fourth icon** opens a popup window to **connect to an open server**. A **double click** is required for connecting.<br>
**The fifth icon** opens a popup window to **start a new server**. If available a dedicated server is started.<br>
The game is **downloaded automatically** if not available. 
## Settings
[[images/settings_window.PNG]]<p>
The **username** and **gamepath** can be **changed** in this window.
## Friendslist
[[images/users_window.png]]<p>
This window **shows all users** logged into the _Server_. **Right clicking** a user allows to **copy** the **ip-address** to the clipboard or to **connect** to the last **opened server** of this user.<br>
If a user has **opened a game** the **icon** of the last opened game is **shown** in front of the user.
## Food-Ordering
[[images/food_ordering_window.PNG]]<p>
This window can be used to **organize the food-ordering**. It shows all users and their food-order as a list.
## Serverbrowser
[[images/serverbrowser_window.png]]<p>
In this window **all open servers** are shown **by user**. At the **first column** the **user** is choosed and then in the **second column** the **servers opened** by this user are shown. **Right clicking** a user allows to **copy** the **ip-address** to the clipboard or to **connect** to the last **opened server** of this user.<br>