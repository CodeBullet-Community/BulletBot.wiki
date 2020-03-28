# Commands List Readme

UNDER CONSTRUCTION

## Required Rank

To determine whether or not a user can use one of BulletBot's command, each command has a required rank (or permission set) that the user must have. All the possible ranks included bot master, admin, mod, and member. Below is a description of each rank and what server permissions must be enabled to make a user/role [specified] rank.

### Bot Master

Bot masters have no restrictions when it comes to using BulletBot. They can perform any command, no matter their server, role, or user level permissions.

Bot masters are added when creating and apply the [settings document](https://github.com/CodeBullet-Community/BulletBot/blob/master/docs/database/settings.md) to the database.

### Admin

Users in the admin rank are able to use BulletBot commands that are used to manage the server. It is capable of using any commands that require the mod and member rank.

People who already have the admin perms through server roles, are automatically get admin rank permissions. If you want to add or remove member and/or roles from this rank, you can do so using `?!admin [add/rem] [mention/userID]`. It's recommended to only give this command to users who already have admin level privileges via server roles.

### Mod

The mod rank are able to use command that moderate the server. Users in this role are not capable of using admin ranked commands, though can still use member ranked commands.

### Immune

bla bla bla bla bla bla

### Member

By default, every non-admin member is a `Member`. This rank has the most basic and doesn't have perms to perform any commands requiring a higher rank.

## IMPORTANT

Because ranks such as the bot master, admin, mod, and immune are capable of negating server, role, and user permissions, be careful to who you give these ranks.
