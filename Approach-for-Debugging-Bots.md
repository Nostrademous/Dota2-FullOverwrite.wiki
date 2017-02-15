## Up Front Setup (Enable console and console logging):
### This will allow a hotkey (default '\') to activate the console and will log all console output to a special file in the dota 2 directory
* Go to Steam Library
* Right click Dota 2
* Select properties
* On the General Tab, select Set Launch Options.
* Add the text inside the quotes to the options: "-console -condebug"
* Create this folder: C:\Program Files (x86)\Steam\steamapps\common\dota 2 beta\game\dota\scripts\vscripts\bots
* Place your bot code in a special folder <<Dota Game install Dir>>\game\scripts\vscripts\bots (e.g D:\SteamLibrary\steamapps\common\dota 2 beta\game\dota\scripts\vscripts); Usually by directly git cloning into that directory.  E.G. git clone git@github.com:Nostrademous/Dota2-FullOverwrite.git bots

## Setting up a bot game to test your bots
* Start a lobby
* Make it private (give it a name and a password and set lobby visibility to unlisted)
* Allow cheats by clicking the box
* Under Advanced Lobby Settings
** Change Radiant and Dire Difficulty to Unfair
** Select your bots "Local dev script" under Radiant or Dire bots and Select whatever the other bots are that you want to use.

