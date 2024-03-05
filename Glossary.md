The following page outlines some important or interesting things of note regarding bot operation.

# `Availability`
A `TUser`'s `Availability` is a construct that simply facilitates understanding between the trainer and trainee assigned to a `Training` instance. The trainee should fill out their availability upon making a profile and registering for a `Training`. A qualified `TUser` may query a `TUser`'s `Availability` to coordinate scheduling.


***
# `Qualification`
A `TUser` must have one or more attached `Qualification` instances in order to be considered a 'Trainer'. The level of a `Qualification` may be any of the following:
* Active
* On Hold
* Inactive
* Pending

### Please Note
At present, no differentiation between qualification levels is recognized by the bot. This means that regardless of the level, the `TUser` will be considered "qualified" to train, and thus be able to accept trainees.


***
# `Sign-Up Message`
The `SignUpMessage` is intended to be a clean and simple interface that allows qualified `TUsers` (Trainers) to pick up other `TUsers` (Trainees) that have registered themselves for training in a `Position`.

When posting the `SignUpMessage`, the bot will cache a reference to the `TextChannel` in which the message has been posted. This allows the bot to keep that same message automatically updated as individuals register for training and Trainers pick up those trainings.

***
# `TUser Objects`
`TUser` objects are the internal bot representation of a Discord server member who has been registered with the training system. The `TUser` class is not only responsible for maintaining a handle to the Discord `User` instance, but also carrying handles to the `Availability`, `Qualifications`, and `UserConfiguration` instances for that individual.

The lifespan of a `TUser` is intended to exceed the lifespan of the bot, and as such, the above-mentioned data instances are stored externally in a secure PostgreSQL database.

***