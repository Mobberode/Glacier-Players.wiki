# Function Tags
## Food Items
`glacier_players > tags > function > extensions > inventory > foods`

Activates when the function for checking and setting food runs.

Support for modded foods like "Beef Stew" from the Farmers Delight mod via the function tag.
`glacier_players\function\player\hunger\eat\food_inventory\success\get\get_set_food_info`

## Drinkable Items
(Potions or whatever is drinkable)
`glacier_players > tags > function > extensions > inventory > drinks`

Activates when the function for checking and setting drinks runs.
`glacier_players\function\player\hunger\eat\consume\properties\potion\set_effects`

Support for modded drinks like a potion with a custom effect like "Explosive" via the function tag.

## Convert upon consumption Items
`glacier_players > tags > function > extensions > inventory > foods_convert`

Activates when the function for converting items into another runs.
`glacier_players\function\player\hunger\eat\consume\convert\food_tree`

Support for custom consumables that convert into another item via the function tag.

## Bed-affected Dimensions
`glacier_players > tags > function > extensions > interactions > bed_affected_dimensions`

Runs function(s) that checks for additional dimension(s)

# Item Tags
## Custom Equipment Item
`glacier_players > tags > item > tools > misc > custom`

Items that don't explicitly fit into the armour, tool or any other category should be in here.

If it's met. It will run any function tag files that is contained in
`glacier_players > tags > function > extensions > inventory > equipment > misc`

## Spawn Eggs 
`glacier_players > tags > item > tools > misc > spawn_eggs`

Support for additional spawn eggs.

## Converts to Bowl
`glacier_players > tags > item > converts_to > bowl`

## Converts to Bucket
`glacier_players > tags > item > converts_to > bucket`

## Converts to Glass Bottle
`glacier_players > tags > item > converts_to > glass_bottle`

# Legacy
## Function Tags
### Hunger

Used for Releases 23 or under.
#### Consumable Properties
`glacier_players > tags > function > extensions > inventory > food_properties`

Makes food items that gives multiple effects when consumed easier to emulate

### Visual Storage

These are only used for Releases 17 or under.

You can append contents that are based in text json. They can be in their own separate .mcfunction files.
#### Names
`glacier_players > tags > function > extensions > names > get_names`

Provides custom names for Glacier Players to use

#### Text Types

`glacier_players > tags > function > extensions > speech > text > get_(type)_contents`

Text Types are `idle, death, poll, me, connect, response, panic, totem_popped and disconnect` These will be for custom messages. An example is in the template.

#### Voice Lines
`glacier_players > tags > function > extensions > speech > voice > get_voice_contents`

A Resource Pack is needed to provide the sounds and to note. The sound files need to be in the `.ogg` format. An example is in the template.