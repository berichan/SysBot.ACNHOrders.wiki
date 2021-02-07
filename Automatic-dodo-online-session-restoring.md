SysBot.ACNHOrders includes a mode that restores the online sessions after a network crash (eg after someone leaves quietly or crashes during their arrival animation). It is best used with endless treasure islands, you may [freeze your island's items](https://www.youtube.com/watch?v=1_0FbbIZLqM) such that they replenish on fly-in for other users while using the orderbot, so that no input is required from you.

[Watch this video](https://youtu.be/vDmGlJ2LlGY) to see this functionality in action.

To do this, you must set up the OrderBot like usual, with all anchors in place. Your drop position anchor (anchor 1) should be where you want to be teleported after the session is restored: [https://github.com/berichan/SysBot.ACNHOrders/wiki/Discord-bot-setup](https://github.com/berichan/SysBot.ACNHOrders/wiki/Discord-bot-setup)

Once you have setup the bot, follow the instructions below.

## Online session restoration

Prior to starting, ensure you have frozen your island's items using ACNHMobileSpawner and my modified sys-botbase if you are using this functionality.

1) Start your game, wait either somewhere on your map (not in the airport or in a building!).
2) In your config.json, change the "LimitedDodoRestoreOnlyMode" value to true, and (optionally) "RestoreModeRefreshMap" to true if you want your map regenerated. Then restart the exe if it was running.
3) The bot will automatically create an online session for you bu talking to Orville and fetching a dodo code.

From this point on, if the online session ends then then bot will try to get a new one (endlessly, until it succeeds)

The dodo code will be saved to a file called "Dodo.txt" in the executable folder.
