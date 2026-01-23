## Mod Abuse Warning System
- This system will trigger a notification if a moderator performs **too many actions in a set period of time**.
	- You can configure the amount of actions, the time period, as well as the types of actions that should be monitored.
	- This is designed to help catch potential mod abuse early on.
	- By default the system checks for the following actions: BanUser, RemoveLink, SpamLink, RemoveComment

	![Mod Abuse Warning System](https://raw.githubusercontent.com/laserman120/discord-bridge/62e9f69ec8b898da4d2ae03d7e42d886a126e6dd/assets/ModAbuseWarningSystemSettings.png)

- Example:
	- With the configuration set to 20 actions in 10 minutes it would trigger a message if a moderator performs **over** 20 actions in a timespan of 10 minutes.