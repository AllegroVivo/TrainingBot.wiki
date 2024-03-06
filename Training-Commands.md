The following commands are available as part of the `Training` module.

# `Profile`

_(`/training profile`)_

This command is intended as the primary user dashboard for administrator users and takes a single parameter, `<User>`, which represents the server member whom you wish to query.

Please Note: In the event an internal `TUser` instance owned by the given member cannot be located in the bot cache, one will be created automatically behind the scenes.

The menu displayed has an array of buttons allowing for modification of the `TUser`'s attributes.

### `Edit Name`
Edits the internal bot name of the `TUser`.
### `Edit Availability`
Edits the given `TUser`'s `Availability`.
### `Add Training`
Allows the `TUser` to add a `Training` to their profile.
### `Remove Requirement`
Allows the `TUser` to remove a `Training` to their profile. (Note: This is disabled if there are no trainings to remove.)

***