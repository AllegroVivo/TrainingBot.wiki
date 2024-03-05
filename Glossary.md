The following page outlines some important terms involved in bot operation.

# `Availability`
A `TUser`'s `Availability` is a construct that simply facilitates understanding between the trainer and trainee assigned to a `Training` instance. The trainee should fill out their availability upon making a profile and registering for a `Training`. A qualified `TUser` may query a trainee's `Availability` to coordinate scheduling.

***
# `Paginator`
A `Paginator` is the fancy name for a set of buttons attached to a message that allow you to loop through multiple embeds one at a time, dynamically loading each one individually and typically providing additional functionality for the given page.

![image](https://github.com/AllegroVivo/TrainingBot/assets/79615185/bd68d1db-148d-4f17-bb72-28e1715e2108)

Note that, in this image, we're viewing the trainer dashboard, where a trainer may have more than one `TUser` training underneath them. So, instead of somehow lumping all the trainee and `Requirement` data onto a single embed, making it cluttered and messy, we have a `Paginator` that allows the trainer to flip between much simpler pages of information about the `Training` instances under them.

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