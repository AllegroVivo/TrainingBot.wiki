The following commands are available as part of the `Positions` module.

# `Add Position`

_(`/positions add`)_

The `Add Positions` command should be invoked when adding a new RP job position to the bot.

This command takes a single parameter, `<Name>`, which represents the name of the new `Position`. (ie. Bartender, Gamba, Pillow, etc...)

After creating the new position, the position status menu will be displayed automatically. (See below for description.)

❗Be aware that due to potential data integrity concerns, `Position` objects may ___NOT___ be deleted from the bot, only disabled.

### Possible Exceptions
* `PositionAlreadyExists` - When the name provided matches the name of a `Position` already registered with the bot.

***
# `Position Status`

_(`/positions status`)_

The `Position Status` command should be used when the user wants to either view or change the status of a currently existing job `Position`.

This command takes a single parameter, `<Name>`, corresponding to the name of the `Position` to query. (ie. Courtesan, RP Flex, Security, etc...) Please Note: In the event a `Position` with the given name cannot be found, it will be created automatically for you. 

The menu displayed has an array of buttons allowing for modification of `Position` elements.

### `Edit Name Button`
Allows the user to edit the name of the `Position` in question. This _IS_ case-sensitive.
### `Add Requirement Button`
Allows the user to add a `Requirement`, or 'checklist item' to a `Position`. All requirements must be 'checked off' by a Trainer to complete a given individual's `Training`.
### `Remove Requirement Button`
Allows the user to permanently remove a `Requirement` from a `Position`. (Note: This is disabled if there are no requirements to remove.)

***
# `Global Requirements`
_(`/positions global_reqs`)_

The Global Requirements command is intended for use when creating a `Requirement` mandatory for __ALL__ job trainings. This could be useful for something like a Code of Conduct review or some other common training module activity.

The menu displayed will be populated with the following buttons:
### `Add Requirement Button`
Allows the user to add a global `Requirement`, or 'checklist item' to the global requirements list - requirements that must be completed for all types of `Training`.
### `Remove Requirement Button`
Allows the user to permanently remove a `Requirement` from the global requirements list. (Note: This is disabled if there are no Requirements to remove.)

***