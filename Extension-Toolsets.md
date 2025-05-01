## Introduction
You can make your extension have Toolsets that are basically the settings of an extension. Be free with what you can do!
***
## Setting your `toolset_function`
Named as `mount_tool_info.mcfunction` in the template. You will find where you can change your `toolset_function`! This is what is listed in the template:

`data modify storage minecraft:glacier_players.extensions ext_namespace append value {toolset_function:"ext_template:tools/give_toolset"}`

Look for `{toolset_function:"ext_template:tools/give_toolset"}` and change the contents inside `toolset_function` to be the function in your extension that will give the toolset. Once you have done that. The data pack will basically handle everything for you at this point except for one thing.
***
## Make your own settings!
You have to still manually make the settings themselves and how you want the players to interact with the settings is up to you. Go wild with it!
***
## Enabling Toolsets (Legacy)
If you want your extension to have toolsets. Listed in the load function should be something like this:

`scoreboard players set #ExtToolsEnabled glacier_players.extensions <value>`

You can replace `<value>` with a 0 to disable, 1 to enable. Simple!