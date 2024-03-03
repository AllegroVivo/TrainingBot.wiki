The following commands are available as part of the `Admin` module.

# `User Status`

_(`/admin user_status`)_

This command is intended as the primary user dashboard for administrator users and takes a single parameter, `<User>`, which represents the server member whom you wish to query.

Please Note: In the event an internal `TUser` instance owned by the given member cannot be located in the bot cache, one will be created automatically behind the scenes.