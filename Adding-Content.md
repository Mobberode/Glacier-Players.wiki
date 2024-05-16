## Extension Directories
In your Extension. You should have 2 folders in the data folder in your extension. `expai_glacier_players` and `your_extension_namespace`. In the `expai_glacier_players` folder. It will be mainly used for tag functions and in `your_extension_namespace/data/expai_glacier_players/tags/functions` is where all the files inside directories that lead to your .mcfunction files in `your_extension_namespace/data/extension_namespace/functions/file_example` Don't forget to also rename the template namespace to your namespace!
***
## Setting Load Parameters
In `your_extension_namespace/data/extension_namespace/functions` There should be a `load_extension.mcfunction` (file name preferred but it can be different) In that function should be multiple things.
`#ExtNames`, `#ExtConnectLines`, `#ExtDisconnectLines`, `#ExtIdleLines`, `#ExtDeathLines`, `#ExtMeLines`, `#ExtPollLines` and `#ExtVoiceLines`. Depending on how much of each has custom lines that the amount needs to be specified for each one. These are important to set correctly because when the game wants to get a name or line. It will run `/random` and it will specify 1 to whatever is the combined amount from when it combined extensions into the base Glacier Players.
***
## Notification on Extension Load
There will be a notification on startup that will be ran that uses the provided storage contents of `expai_glacier_players.extensions extension_visuals`

**`data modify storage `expai_glacier_players.extensions extension_visuals` set value '{"text": "[ext_template] I am the one who loads again","color": "green"}'`**

This is going to be used on startup as the notification and you can change it as much as you want in JSON. Just don't remove the `'` from the start and the end otherwise things will get messy.
***
## Names and Text Lines
Make several folders that relate to a name or a text type which are `idle, death, poll, me, connect and disconnect` and in the json files for executing the functions for custom names/lines. You can customise how the functions are named for freedom. The only requirement is a json that leads to a function that has custom names or lines included. An example is in the template.
***
## Voice Lines
This has the same steps as the above section but a resource pack is needed to provide the sounds and to note. The sound files need to be in the .ogg format and should be all lowercase for the file names. An example is in the template.