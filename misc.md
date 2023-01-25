Note: All modules have a default `enabled` and `keybind` setting which is not listed here.

# AllowBlockedServers

Allows you to join servers that have been blocked by Mojang.

# AutoSign

Automatically writes text on signs you place. (/set auto_sign text "Hi")

<details>
<summary>Settings (4)</summary>
<br>

> ## Sign Text
>
> ### line1 - String
>
> No description provided.
>
> ### line2 - String
>
> No description provided.
>
> ### line3 - String
>
> No description provided.
>
> ### line4 - String
>
> No description provided.
>
</details>

# BlockDistance

Displays the distance to the block you are looking at

# CameraClip

Lets your 3rd person camera clip through blocks

# CameraDistance

Sets how far away the 3rd person camera is

<details>
<summary>Settings (1)</summary>
<br>

> ## General
>
> ### Distance - Double
>
> Camera Distance in blocks
>
</details>

# FakeVanilla

Reports to be a vanilla client when joining servers

<details>
<summary>Settings (1)</summary>
<br>

> ## General
>
> ### brand - String
>
> No description provided.
>
</details>

# ForceFly

Forces the client to allow you to fly ingame.

<details>
<summary>Settings (1)</summary>
<br>

> ## General
>
> ### flyTickCutoff - Integer
>
> The amount of ticks to wait before dropping the player (to prevent getting kicked for flying)
>
</details>

# ForceGameTime

Forces the client world's time of day.

<details>
<summary>Settings (1)</summary>
<br>

> ## General
>
> ### ForceTime - Integer
>
> Force the in game time to a specific value
>
</details>

# ForceWeather

Forces the weather of the client rendering. (C)lear, (R)ain, (T)hunder

<details>
<summary>Settings (1)</summary>
<br>

> ## General
>
> ### Weather - Enum<Weather>
>
> The weather to force on the client side world
>
> #### Options
>
> - CLEAR
> - RAIN
> - THUNDER
</details>

# NoForceResourcePack

Stops servers from requiring you to have an resource pack installed.

# DisableFrontPerspective

Removes the front perspective from perspective switching

<details>
<summary>Settings (3)</summary>
<br>

> ## General
>
> ### Allow back perspective - Boolean
>
> No description provided.
>
> ### Allow front perspective - Boolean
>
> No description provided.
>
> ### Allow normal perspective - Boolean
>
> No description provided.
>
</details>

# NoGlobalSounds

Disables playing all global sounds. (Wither Spawn, End Portal Open, Dragon Death)

<details>
<summary>Settings (3)</summary>
<br>

> ## General
>
> ### Disable Dragon Death - Boolean
>
> Disables the global dragon death sound
>
> ### Disable End Portal - Boolean
>
> Disables the global end portal opening sound
>
> ### Disable Wither - Boolean
>
> Disables the global wither spawn sound
>
</details>

# NoPause

Keeps the game from pausing in singleplayer.

# NoTelemetry

Disables the builtin telemetry system added in 1.18

# PacketCanceler

Cancels the specified packets.

<details>
<summary>Settings (3)</summary>
<br>

> ## General
>
> ### Client Packets - List
>
> Packets to the client.
>
> ### Debug - Boolean
>
> Prints debug messages when a packet is canceled.
>
> ### Server Packets - List
>
> Packets to the server.
>
</details>

# PrintDeathCords

Prints your coordinates on death

# SoundControl

Lets you control the volume of every sound event. Ground Control To Major Tom.

<details>
<summary>Settings (1)</summary>
<br>

> ## General
>
> ### Sound Events - List
>
> No description provided.
>
</details>

# TickSpeed

Sets the clients tick speed in MSPT

<details>
<summary>Settings (1)</summary>
<br>

> ## General
>
> ### MSPT - Double
>
> Sets the MSPT (milliseconds per tick) of the client side game loop
>
</details>

# WindowTitle

Changes the window title

<details>
<summary>Settings (2)</summary>
<br>

> ## General
>
> ### Refresh Period - Double
>
> The number of ticks between each refresh of the window title.
>
> ### Title Formatter - String
>
> No description provided.
>
</details>

