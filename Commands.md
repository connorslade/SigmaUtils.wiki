# Commands

Sigma utils has a command system that can be accessed with the `/util <SUB_CMD> [OPTIONS...]`.
Some commands take some time to run and in order to not freeze the game they start async tasks.

### About

`/util about`

Prints the version of SigmaUtils.
Ex: `Σ] Sigma Utils v0.1`

### Chat

`/util chat <MESSAGE>`

Sends your text as a chat message.
This can be used to send chat messages that start with slash on some servers.

### Fotd

`/util fotd`

Gets the fact of the day from [fotd.connorcode.com](https://fotd.connorcode.com/).
Because this request can take some time it starts an async [task](#task).

### Map

`/util map (info | save)`

Lets you get info and save images from maps.
You must be looking at or holding a filled map for this command to run.

The info sub command tells you the map ID, scale and if it is locked.

The save sub command saves the map to your screenshots folder with the name of `map_<MAP_ID>.png`.

### Run

`/util run <FORMAT_STRING> [COOLDOWN]`

This command lets you run a command or send a chat message formatted with every online player name.
You make a format string like `"Hello %PLAYER_NAME%"` and this will say hello to all online players (including yourself).

If you use multiple formatters in the format string it will go through all permutations.
Prefixing your format string with a slash will make it run commands.

<details>
<summary>Example</summary>

For the following examples the players "Sigma76", "Notch" and "Delta68" will be online.
Ex: `/util run "%PLAYER_NAME% says hello to %PLAYER_NAME%".

```
Sigma76 says hi to Sigma76
Notch says hi to Sigma76
Delta68 says hi to Sigma76
Sigma76 says hi to Notch
Notch says hi to Notch
Delta68 says hi to Notch
Sigma76 says hi to Delta68
Notch says hi to Delta68
Delta68 says hi to Delta68
```

</details>

The cooldown field lets you give a delay in milliseconds on how long should be waited between each command or chat message being sent.
Because this command can take a while to run it runs within an async [task](#task).

Available formatters:

- PLAYER_NAME
- PLAYER_UUID

In the future I plan to add support for transformers referencing used formatters and more formatters.

### Save

`/util save`

Saves the clients settings.
This command is useful because the commands that alter module state (en/disabled + config) don't save the client config.

### Set

`/util set <MODULE> <SETTING> <VALUE>`

Lets you set config values on some modules.
EX: `/util set camera_distance distance 15`

The config changes aren't automatically saves, you must use [`/util save`](#save) to do that.

### Task

`/util task (list | kill <UUID> | stop <UUID>)`

Because some commands can take time to execute, which would freeze the main thread some commands start up async tasks.
These tasks can be views with the `/util task list` command, which will output a bulleted list with the task name and a segment of its UUID (you can click the UUID to copy it).

If you want to stop a task you can ask it to by using `/util task kill <UUID>`.
This will only work if the task stops itself after receiving the message.

If a task doesn't stop with the stop sub command you can try killing it with `/util task kill <UUID>`.
This sub command just kills the task.

### Toggle

`/util toggle <MODULE> <VALUE>`

Just lets you set the value of a module.
EX: `/util toggle minceraft true`

The config changes aren't automatically saves, you must use [`/util save`](#save) to do that.
