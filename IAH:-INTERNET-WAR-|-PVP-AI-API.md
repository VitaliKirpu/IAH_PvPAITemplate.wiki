Most of the PvP API is shared with Singleplayer API.

You can read more about Singleplayer API here.

https://github.com/VitaliKirpu/IAH_SinglePlayerAITemplate/wiki/IAH:-INTERNET-WAR-%7C-SINGLEPLAYER-AI-API

It's advised to be familiar with single-player API and how basic single-player API works before you can use PvP API. In particular, how endpoints /v1/botaction, /v1/apipassword and /v1/entities.

***

PvP API works on the principle of Red Vs. Blue Round-Based Arena Matches, where composition files (JSON data) are fed into the battle provision engine, and then remote scripts control these transformed scripts. These remote scripts are the AI that you write.

https://github.com/VitaliKirpu/IAH_PvPAITemplate/blob/master/jblue.json
https://github.com/VitaliKirpu/IAH_PvPAITemplate/blob/master/jred.json

These files are straightforward; they define teams, what bots teams have, and what equips alongside some dyes and decoratives they possess. You see a lot of numbers specified in the files; these are IDs, you can find all IDs in the official Game Wiki: [https://iamhacker.cc/wiki](https://iamhacker.cc/wiki)

A few Important considerations when dealing with composition JSON files: You always need to define at least one Remote User Bot (ID 30), and you need to define a hacker type, you can find hackerType's here: https://github.com/VitaliKirpu/IAH_SinglePlayerAITemplate/wiki/IAH:-INTERNET-WAR-%7C-SINGLEPLAYER-AI-API

Dyes: They are arrays because you can combine dyes together; if you combine Red and Green dyes, you can create a yellow color.

WeaponMods: These are weapon mods, like clip mod, barrel mod, charm accessory and scope mod. Certain weapons have just one slot, but some weapons have many. Do note that weapon mods apply to custom weapons that you equip (equips array), not all bots can have equipable weapons, you need a WEAPON SWAP Tag for that.
***

To launch Provision Engine in the local environment, you need to create a shortcut of IAH Executable.

![https://i.gyazo.com/b1e189ff74e6a6e738f8d7a6d2d2e6ab.png](https://i.gyazo.com/b1e189ff74e6a6e738f8d7a6d2d2e6ab.png)

You then need to provide three arguments. The first argument is -provision; this tells the game that you intend to use Provision Engine and want to create a match from 2 JSON files, which define what teams will fight each other.

These JSON files need to be loaded into the game by using -jblue <filepath> and, respectively, for the red team -jred <filepath>.

If you do everything correctly, the battle should start, and if you have AI running, some action should happen on screen. You need a valid API Key for the Battle Provision Engine to launch. Only one provision JSON needs to have an API Key, and API Key will be used to Link your AI with that composition JSON during the match via /v1/apipassword endpoint.

### /v1/matchstate

**GET** Query match state. 

Returns

blueTeamLIFE int, 
redTeamLIFE, int, 
redTeamName string,
blueTeamName string,

status string.
(IN_PROGRESS,DRAW, RED_WON, BLUE_WON)

**Final Notes from Developer**
_It's actually advised that you create software that can generate composition JSON files. You can, for example, extract data from the official Game Wiki page and then create a Windows Forms app or some other type of software that will allow you to create these files via GUI, but it's up to you, really._
