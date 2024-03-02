The following commands are available as part of the `Positions` module.

# `Add Position`

_(`/positions add`)_

The `Add Positions` command should be invoked when adding a new RP job position to the bot.

This command takes a single parameter, `<Name>`, which represents the name of the new Position. (ie. Bartender, Gamba, Pillow, etc...)

After creating the new position, the position status menu will be displayed automatically. (See below for description.)

### Possible Exceptions:
* `PositionAlreadyExists` - When the name provided matches the name of a Position already registered with the bot.

***


# `Position Status`

_(`/positions status`)_

The `Position Status` command should be used when the user wants to either view or change the status of a currently existing job position.

This command takes a single parameter, `<Name>`, corresponding to the name of the Position to query. (ie. Courtesan, RP Flex, Security, etc...)

The menu displayed has an array of buttons allowing for modification of position elements.

* `Edit Name`: Allows the user to edit the name of the Position in question. This _IS_ case-sensitive.
* `Edit
