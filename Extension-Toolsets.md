## Introduction
You can make your extension have Toolsets that are basically the settings of an extension. Be free with what you can do!
***
## Setting your `toolset_function`
Named as `mount_tool_info.mcfunction` in the template. You will find where you can change your `toolset_function`! This is what is listed in the template:

### Release 24+
`data modify storage glacier_players:extensions ext_namespace append value "ext_template:tools/give_toolset"

### Release 23<
`data modify storage glacier_players:extensions ext_namespace append value {toolset_function:"ext_template:tools/give_toolset"}`

Make the function that `toolset_function` leads to and be free to add in anything. You will have to do all the manual work for the settings themselves.
***
## Enabling Toolsets (Legacy)
If you want your extension to have toolsets. Listed in the load function should be something like this:

`scoreboard players set #ExtToolsEnabled glacier_players.extensions <value>`

You can replace `<value>` with a 0 to disable, 1 to enable. Simple!