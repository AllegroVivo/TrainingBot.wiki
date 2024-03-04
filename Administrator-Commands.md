The following commands are available as part of the `Admin` module.

# `User Status`

_(`/admin user_status`)_

This command is intended as the primary user dashboard for administrator users and takes a single parameter, `<User>`, which represents the server member whom you wish to query.

Please Note: In the event an internal `TUser` instance owned by the given member cannot be located in the bot cache, one will be created automatically behind the scenes.

The menu displayed has an array of buttons allowing for modification of the `TUser`'s attributes.

### `Edit Name`
Edits the name of the `TUser` in question.
### `Edit Notes`
Edits the internal of the `TUser` in question. This field is only visible by admin users running this specific command.
### `Edit Availability`
Edits the given `TUser`'s `Availability`.
### `Add Qualification`
Adds a training `Qualification` for a `TUser`.
### `Modify Qualification`
Edits the `QualificationLevel` of a job `Qualification` attached to a `TUser`. Qualification levels are hard-coded into the bot, but are easily adjustable. Currently no special handling behavior exists for the "In Progress" level. (Note: This is disabled if there are no qualifications to modify.)
### `Remove Qualification`
Removes a job `Qualification` from a `TUser`. (Note: This is disabled if there are no qualifications to remove.)
### `Add Requirement`
Allows the admin to add a `Requirement`, or 'checklist item' to a `Position`. All requirements must be 'checked off' by a Trainer to complete a given individual's `Training`.
### `Remove Requirement`
Allows the user to permanently remove a `Requirement` from a `Position`. (Note: This is disabled if there are no requirements to remove.)

***
# `Post Sign-Up`

_(`/admin post_signup`)_

Running this command will post the `Sign-Up Message` in the given channel. This will enable trainers to pick up `Training` instances for which they are qualified. 

This command takes a single parameter, `<Channel>`, which is a mentionable representing the channel where the message should be sent.

In the event that a `SignUpMessage` is already posted ___anywhere in the server___, that message will be deleted and the newly-posted message will become the only instance.

***
# `Set Log Channel`

_(`/admin set_log_channel`)_

This command simply sets the output channel for bot logs to the channel provided. Keep in mind, you cannot unassign the bot log channel, you may only modify it.

This command takes a single parameter, `<Channel>`, which is a mentionable representing the channel where the logs should now be sent.

***