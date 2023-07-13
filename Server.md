# AutoTradeCycle

Automatically cycles a villager's trades until you get the desired trade. To use put a few workstations in your offhand and the tool to break it in your main hand. Enable the module and place the workstation.


<details>
<summary>Settings (6)</summary>
<br>

> ## Enchantment
>
> ### Enchantment - Selector\<Enchantment\>
>
> The enchantments that will stop the cycling.
>
> ### Enchantment Level - Integer
>
> The min level of the enchantment required.
>
> ## General
>
> ### Trade Type - Enum\<TradeType\>
>
> The type of trade to look for.
>
> #### Options
>
> - EnchantedBook - Looks for a specific enchantment on an enchanted book.
> - Item - Looks for a specific item type.
> ### Verbose - Boolean
>
> Print extra information to chat.
>
> ## Item
>
> ### Item - Selector\<Item\>
>
> The items that will stop the cycling.
>
> ### Item Amount - Integer
>
> The min amount of the item required.
>
</details>

# AutoVoidTrade

Automatically performs void trading.


<details>
<summary>Settings (5)</summary>
<br>

> ## General
>
> ### Auto Restart - Boolean
>
> Tries to automatically activate the void-trading water stream. This is just done by interacting with the block the player is looking at after trading.
>
> ### Delay - Integer
>
> The delay in ticks between teleporting and trading
>
> ### Trade Index - Integer
>
> The index of the slot in the villager's trade list. (1 is the first slot)
>
> ### Villager Distance - Integer
>
> The distance from the player that the villager must be to be selected
>
> ### Villager Distance - Integer
>
> The distance from the player that the villager must be to trade with them
>
</details>

# BadlionTimers

Shows badlion timers in the HUD


<details>
<summary>Settings (4)</summary>
<br>

> ## General
>
> ### Time Format - Enum\<TimeFormat\>
>
> The format of the time played. (HMS = Hours:Minutes:Seconds) (BestFit = 5 seconds, 3 hours
>
> #### Options
>
> - HMS - Hours, minutes, seconds (HH:mm:ss)
> - BestFit - Best time format (e.g. 1 minute, 2 days)
> ## Hud
>
> ### Color - Enum\<Color\>
>
> The color of the text
>
> #### Options
>
> - Black
> - DarkBlue
> - DarkGreen
> - DarkAqua
> - DarkRed
> - DarkPurple
> - Gold
> - Gray
> - DarkGray
> - Blue
> - Green
> - Aqua
> - Red
> - LightPurple
> - Yellow
> - White
> ### Location - Enum\<Location\>
>
> The location of this hud element. Auto will inherit the location from the 'Hud' module
>
> #### Options
>
> - Auto
> - TopLeft
> - TopRight
> - BottomRight
> - BottomLeft
> ### Order - Integer
>
> The order of the hud module
>
</details>

# BridgeAnalysis

Downloads the wool bridges from the world after a game of hypixel bedwars.


<details>
<summary>Settings (3)</summary>
<br>

> ## General
>
> ### End Regex - String
>
> Regex to match end messages. Triggers wdl.
>
> ### Save Location - String
>
> The folder to save the world downloads into.
>
> ### Server Regex - String
>
> Only run on servers whoes address matches the regex.
>
</details>

# ItemShortcuts

Lets you switch to your weapon or wool with a keybind. Future plans to let you select different item types.


<details>
<summary>Settings (2)</summary>
<br>

> ## Shortcuts
>
> ### Weapon Shortcut - Keybinding
>
> Shortcut to switch to your weapon
>
> ### Wool Shortcut - Keybinding
>
> Shortcut to switch to your wool
>
</details>

# PlayerHistory

Logs every player you see on servers. Kinda cool.


# VictoryMute

Automatically mute the game when you finish a game of bedwars on hypixel


<details>
<summary>Settings (2)</summary>
<br>

> ## General
>
> ### Reduction - Double
>
> Reduction in volume when muted (Percentage)
>
> ### Victory Regex - String
>
> Regex to match victory messages
>
</details>

