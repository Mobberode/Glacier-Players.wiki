## Extension Directories
The `glacier_player` contains all tags that can be edited and added onto. There should be another folder that contains your content that supports Glacier Players.
***
## Notification on Extension Load
There will be a notification on startup that will be ran that uses the provided storage contents of `glacier_players:extensions extension_visuals` This is optional and can be empty.

Release 19<\
**`data modify storage glacier_players.extensions extension_visuals set value '{"text":"[ext_template] I am the one who loads again","color": "green"}'`**

Release >21\
**`data modify storage glacier_players:extensions extension_visuals set value {text:"[ext_template] I am the one who loads again",color: green}`**

This is going to be used on startup as the notification, and you can change it as much as you want in JSON or SNBT depending on the release.
***
## Setting Load Parameters (Legacy R17<)
In `your_extension_namespace/data/extension_namespace/functions` There should be a `load_extension.mcfunction` (file name preferred but it can be different) In that function should be multiple things.
`#ExtNames`, `#ExtConnectLines`, `#ExtDisconnectLines`, `#ExtIdleLines`, `#ExtDeathLines`, `#ExtMeLines`, `#ExtPollLines` and `#ExtVoiceLines`. Depending on how much of each has custom lines that the amount needs to be specified for each one. These are important to set correctly because when the game wants to get a name or line. It will run `/random` and it will specify 1 to whatever is the combined amount from when it combined extensions into the base Glacier Players.