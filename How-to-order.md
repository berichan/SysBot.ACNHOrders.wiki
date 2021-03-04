Ordering items is the same as [SysBot.AnimalCrossing](https://github.com/kwsch/SysBot.AnimalCrossing) but item orders behave slightly differently.

## Order Commands

All commands will stack all stackable items to the maximum value, this does not need to be manually set (but you can do if you want)

`$order <item names>`: You will be queued for the items written in the command, all orders will automatically be spread over 40 slots. So if you order 4 different items then you will get 10 of each. Additionally, if you order an item with variations then all body variations will be included in the order.

`$order [nhi file]`: Simply attach an nhi (New Horizons Inventory) file created by either ACNHMobileSpawner or NHSE to your message with this command and you will be queued for these items. 

## Additional commands (sudo-only)

`$speak`: This will open up the keyboard and say a message, only guaranteed to work while someone is on your island. Supports all languages.

`$checkState`: Will print the state of the next order. Good = the order will start without restarting the game, whereas Bad is the opposite.

`$dodo`: WIll print the current dodo code of the island during someone's order. Be careful not to leak it!

## Support Discord

I have 2 channels in my discord where you can copy/paste/adapt order instructions, as well as a channel for ordering using ACNHMobileSpawner. Feel free to use them as a template for your own channels.

These channels are #how-to-order and #how-to-order-acnhms. If you need help please post in #acnhms-bot-help but please stay on topic, the channel is not for begging people to help you install custom firmware.

[<img src="https://canary.discordapp.com/api/guilds/771477382409879602/widget.png?style=banner2">](https://discord.gg/5bT8XK8dYe)