# AllowShowBarrier

Allows for showing the barrier / light particle when not in creative or holding the item


# Deadmau5Ears

Renders the Deadmau5 ears on every player


# DisableShadows

Disables all entity shadows


<details>
<summary>Settings (2)</summary>
<br>

> ## General
>
> ### Entities - List\<Entity\>
>
> Entities to disable shadows for. Whitelisting an entities will make it not render shadows.
>
> ### Filter Type - Enum\<FilterType\>
>
> Whether to blacklist or whitelist entities.
>
> #### Options
>
> - Blacklist - Only elements in the list will be targeted.
> - Whitelist - All elements except those in the list will be targeted.
</details>

# EntityHighlight

Outlines entities through blocks


<details>
<summary>Settings (2)</summary>
<br>

> ## General
>
> ### Disable on F1 - Boolean
>
> Turns off when in F1 mode
>
> ### Glowing Entities - List\<Entity\>
>
> Edit which entities are highlighted and what color.
>
</details>

# EntityNoRender

Prevents rendering of entities


<details>
<summary>Settings (2)</summary>
<br>

> ## General
>
> ### Entities - List\<Entity\>
>
> Entities to disable rendering for. Whitelisting an entities will make it not render.
>
> ### Filter Type - Enum\<FilterType\>
>
> Whether to blacklist or whitelist entities.
>
> #### Options
>
> - Blacklist - Only elements in the list will be targeted.
> - Whitelist - All elements except those in the list will be targeted.
</details>

# FlippedEntities

Always render entities upside down!


<details>
<summary>Settings (2)</summary>
<br>

> ## General
>
> ### Entities - List\<Entity\>
>
> Entities to render flipped. Whitelisting an entities will make it not render flipped.
>
> ### Filter Type - Enum\<FilterType\>
>
> Whether to blacklist or whitelist entities.
>
> #### Options
>
> - Blacklist - Only elements in the list will be targeted.
> - Whitelist - All elements except those in the list will be targeted.
</details>

# FullBright

There shall be no darkness


<details>
<summary>Settings (1)</summary>
<br>

> ## General
>
> ### Gamma - Double
>
> The gamma value
>
</details>

# NoArmor

Dont render armor. Its that simple.


<details>
<summary>Settings (2)</summary>
<br>

> ## General
>
> ### Entities - List\<Entity\>
>
> Entities to disable armor rendering on. Whitelisting an entities will make it not render armor.
>
> ### Filter Type - Enum\<FilterType\>
>
> Whether to blacklist or whitelist entities.
>
> #### Options
>
> - Blacklist - Only elements in the list will be targeted.
> - Whitelist - All elements except those in the list will be targeted.
</details>

# NoBreakParticles

Disables rendering block break particles


# NoDarkSky

Disables the black sky effect when your camera is under sea level


# NoFog

Disables fog rendering


# NoHurtTilt

Disables the camera tilt on damage effect


# NoWorldBorder

Disables rendering the world border


<details>
<summary>Settings (1)</summary>
<br>

> ## General
>
> ### Disable on shrink - Boolean
>
> Will show the world border again if it shrinks. Will reset if you join another world or disable and re-enable.
>
</details>

# ParticleControl

Lets you disable particles from rendering.


<details>
<summary>Settings (2)</summary>
<br>

> ## General
>
> ### Filter Type - Enum\<FilterType\>
>
> Weather to whitelist or blacklist particles.
>
> #### Options
>
> - Blacklist - Only elements in the list will be targeted.
> - Whitelist - All elements except those in the list will be targeted.
> ### Particles - List\<\>
>
> No description provided.
>
</details>

# ShowInvisibleEntities

Render all invisible entities


<details>
<summary>Settings (3)</summary>
<br>

> ## General
>
> ### Entities - List\<Entity\>
>
> Entities show while invisible. Whitelisting an entities will make it not render flipped.
>
> ### Filter Type - Enum\<FilterType\>
>
> Whether to blacklist or whitelist entities.
>
> #### Options
>
> - Blacklist - Only elements in the list will be targeted.
> - Whitelist - All elements except those in the list will be targeted.
> ### Opacity - Double
>
> Opacity of invisible entities.
>
</details>

# TextureRotations

Allows you to change the seed of the texture rotation hash function


<details>
<summary>Settings (3)</summary>
<br>

> ## General
>
> ### Auto Refresh - Boolean
>
> Automatically rerender world when module is enabled / disabled.
>
> ### Mode - Enum\<Mode\>
>
> The mode this module will run in. Either disabled texture rotations, or uses the seed you provided.
>
> #### Options
>
> - Consistent - Uses the same rotation for every block
> - Seeded - Uses a custom seed to generate a random rotation for each block. Default: 42317861
> ### Seed - Integer
>
> The hash seed used in the 'Seeded' mode, and the value returned in the 'Consistent' mode.
>
</details>

# Titles

Adds in-game titles to different *things*


<details>
<summary>Settings (12)</summary>
<br>

> ## General
>
> ### Precision - Integer
>
> Number of decimal places to show on decimal numbers
>
> ### Scale - Double
>
> No description provided.
>
> ### Text Color - Enum\<Color\>
>
> The color of the text. (who would have thought)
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
> ### Time Format - Enum\<TimeFormat\>
>
> The formatting used for displaying relative times.
>
> #### Options
>
> - Seconds - Ex: 182s
> - BestFit - Ex: 2 Hours
> - Ticks - Ex: 3640
> ### Y Offset - Double
>
> Number of blocks to offset the text from the entity
>
> ## Titles
>
> ### Arrow Despawn - Boolean
>
> Shows the time until an arrow despawns
>
> ### Arrow Infinity - Boolean
>
> Shows if an arrow is infinite. (Not able to be picked up)
>
> ### Item Despawn - Boolean
>
> Shows the time until an item despawns
>
> ### Item Merge Range - Double
>
> The maximum distance between two items to merge their stacks
>
> ### Item Stack Count - Boolean
>
> Shows the number of items in a stack
>
> ### TNT Countdown - Boolean
>
> Shows the time until the TNT explodes.
>
> ### Tamable Owner - Boolean
>
> Shows the owner of a tamable entity
>
</details>

# Zoom

Zoom (Fov multiplier)


<details>
<summary>Settings (4)</summary>
<br>

> ## General
>
> ### Scroll Zoom - Boolean
>
> Makes the scroll wheal modify the zoom. (when in zoom mode)
>
> ### Zoom - Double
>
> FOV Multiplier
>
> ## Smooth Zoom
>
> ### Smooth Zoom - Boolean
>
> Smooth Zoom
>
> ### Tween Ticks - Double
>
> How many ticks it takes to zoom in/out
>
</details>

