Please note that the setup to this bot is much different to other sysbots, and migrating will require you to move both the config.json and anchors.bin file.

Parts of this guide are liberally adapted from [SysBot.AnimalCrossing](https://github.com/kwsch/SysBot.AnimalCrossing) by [kwsch](https://github.com/sponsors/kwsch).

I would also like to credit to [Glaze](https://github.com/Glazelf) for the amazing documentation upkeep he does.

## Setup 
Create a new Discord Application and Bot for your server on Discord's [Developer Portal](https://discord.com/developers/applications).

To invite the Bot to your server, you must generate an OAuth2 URL with the correct permissions. Click on the OAuth2 tab in the sidebar, select bot under "Scopes," and grant your bot permissions. You will need at minimum:  
* Send Messages
* Read Message History
* Embed Links (for the neat embeds such as in `$info`.)

Under the Bot tab, make your bot private to prevent other people from inviting it to their servers and using your Switch.
- Enable ``Privileged Gateway Intents`` and ``Server Members Intent`` under the same tab.

## Before Starting
When you start the application by clicking the `.exe`, the Discord bot will be launched.  

Configure the bot's settings on your server. If you only want it in a few specific channels, remove all the permissions on the bot's role itself and add the role to specific channels only. Ensure that you do not have any other roles that are restricting the bot's permissions (including the "everyone" role), and you enter any extra codes needed if you have 2FA enabled.

**NOTE:** You will need to restart the `.exe` for changes to take affect, after restarting you will also need to set the dodo code again.

## Switch & Game Setup ##
Install either my [sys-botbase](https://github.com/berichan/sys-botbase/releases) or the original [sys-botbase](https://github.com/olliz0r/sys-botbase/releases) and [ldn-mitm](https://github.com/spacemeowx2/ldn_mitm/releases) to your switch running atmosphere if you haven't done already. Both of these are required to run this program.

Download and unzip [ACNH.SysBotOrders](https://berichan.github.io/GetNHSE/?SysBotOrders) to your computer.

1)
Run the SysBot.ACNHOrders.exe file in the SysBot-ACNH-Orders folder
![](https://i.imgur.com/f66QnN7.png)

This will create an empty config.json which you will need to fill out. In t