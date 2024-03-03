The following page outlines some important or interesting things of note regarding bot operation.

# `TUser Objects`
`TUser` objects are the internal bot representation of a Discord server member who has been registered with the training system. The `TUser` class is responsible for maintaining not only a handle to the Discord `User` instance, but also carrying handles to the `Availability`, `Qualifications`, and `UserConfiguration` instances for that individual.

The lifespan of a `TUser` is intended to exceed the lifespan of the bot, and as such, the above-mentioned data referenced within is stored externally in a secure PostgreSQL database.