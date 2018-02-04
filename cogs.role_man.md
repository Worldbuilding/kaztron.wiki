The **RoleManager** cog provides role management functionality for users. It is intended to allow users to join and leave specific roles on their own through bot commands, in order to participate or not participate in certain features (for example, to be able to get highlighted for special-interest news).

## Voice State Update

This cog monitors users' voice channel state. When a user is in a configured voice channel (normally all the public channels), they will be given the `in_voice` role (configurable)—this is generally used to allow only users in voice access to a voice-specific text channel.

Currently, this functionality supports any number of voice channels but only one role. This could be extended if needed—Mods, talk to DevOps.

## Spotlight

Spotlight audience role management is implemented in the [[Spotlight cog|cogs.spotlight]]. It is not handled by RoleManager.

## Other Role Management

**For now, this cog does not have other role management features.** If it is ever needed, we can add general functionality that allows `.command join` and `.command leave` to add/remove a role from the command user—this could be made configurable in the `config.json` file without needing to modify the codebase for each command. Mods: talk to Lao if this is a desired feature.
