# BiomeHud

Shows the biome you are currently located within on the HUD


<details>
<summary>Settings (3)</summary>
<br>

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

# CoordinatesHud

Adds a display on your screen showing your current location


<details>
<summary>Settings (6)</summary>
<br>

> ## General
>
> ### Nether Coordinates - Boolean
>
> When in the overworld or nether, display the coordinates of the other dimension
>
> ### Precision - Integer
>
> The precision of the coordinates displayed
>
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
> ### Nether Color - Enum\<Color\>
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
> ### Order - Integer
>
> The order of the hud module
>
</details>

# EffectHud

Shows all the status effects you have in the HUD


<details>
<summary>Settings (3)</summary>
<br>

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

# FpsHud

Shows the current FPS in the HUD


<details>
<summary>Settings (3)</summary>
<br>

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

# Hud

The basic text hud that can be placed in the corners of the window


<details>
<summary>Settings (3)</summary>
<br>

> ## General
>
> ### Background - Boolean
>
> Weather to render a background behind all hud elements.
>
> ### F3 Hide - Boolean
>
> Hide the HUD when the F3 menu is open
>
> ### Location - Enum\<RealLocation\>
>
> The location of the HUD stack
>
> #### Options
>
> - TopLeft
> - TopRight
> - BottomRight
> - BottomLeft
</details>

# LocalTimeHud

Shows your local time


<details>
<summary>Settings (3)</summary>
<br>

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

# ModuleHud

Shows all enabled modules in the hud


<details>
<summary>Settings (6)</summary>
<br>

> ## General
>
> ### Filter Type - Enum\<FilterType\>
>
> Weather the module selector whitelists or blacklists modules.
>
> #### Options
>
> - Blacklist - Only elements in the list will be targeted.
> - Whitelist - All elements except those in the list will be targeted.
> ### Modules - List\<Module\>
>
> Modules to display in the HUD.
>
> ### Sort - Enum\<Sort\>
>
> The way to sort modules in the list.
>
> #### Options
>
> - None - Don't sort the module list
> - SmallToLarge - Sort the module list by name length
> - LargeToSmall - Sort the module list by name length
> - Alphabetical - Sort the module list by alphabetical order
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

# PingHud

Shows your ping on the HUD


<details>
<summary>Settings (3)</summary>
<br>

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

# ServerHud

Shows the server you are currently on in the HUD


<details>
<summary>Settings (5)</summary>
<br>

> ## General
>
> ### Server Type - Boolean
>
> Show Server Type
>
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
> ### Server type color - Enum\<Color\>
>
> The color of the text of the server type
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
</details>

# TimePlayedHud

Shows how long your client has been open for this session


<details>
<summary>Settings (5)</summary>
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
> ### Time Since - Enum\<TimeSince\>
>
> The time since when the time played should be calculated
>
> #### Options
>
> - GameStart - The time since the client was opened
> - ServerJoin - The time since the current server was joined
> - WorldLoad - The time since the current world was loaded
> - WorldCreate - The time since the current world was created (Uses world time)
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

# TpsHud

Shows the servers TPS


<details>
<summary>Settings (4)</summary>
<br>

> ## General
>
> ### Samples - Integer
>
> The amount of samples to take to average the TPS
>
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

# WatermarkHud

Adds a "Sigma Utils" watermark to the Hud.
You can change the text to anything you want.

<details>
<summary>Settings (4)</summary>
<br>

> ## General
>
> ### Watermark - String
>
> The text displayed as the watermark
>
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

