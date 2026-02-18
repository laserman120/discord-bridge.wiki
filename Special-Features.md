## App Notification System
- This system can give you alerts about important information or updates regarding the app itself.
	- You can seperately select if you want to recieve update notifications and or news notifications.
	- The Mod Mail feed will by default also show update or news notifications. This can be toggled in the settings.

**It is generally recommended to keep these on as a reminder to update the app.**

## Mod Abuse Warning System
- This system will trigger a notification if a moderator performs **too many actions in a set period of time**.
	- You can configure the amount of actions, the time period, as well as the types of actions that should be monitored.
	- This is designed to help catch potential mod abuse early on.
	- By default the system checks for the following actions: BanUser, RemoveLink, SpamLink, RemoveComment

	![Mod Abuse Warning System](https://raw.githubusercontent.com/laserman120/discord-bridge/62e9f69ec8b898da4d2ae03d7e42d886a126e6dd/assets/ModAbuseWarningSystemSettings.png)

- Example:
	- With the configuration set to 20 actions in 10 minutes it would trigger a message if a moderator performs **over** 20 actions in a timespan of 10 minutes.

## Respecting Deletions
- This App will always try to respect deletions. All information that is lost when a post or comment is deleted will also be removed from any messages linked to that item.
- Public messages linked to the item will be deleted instead of updated.
- **Due to discord limitations for how long messages can be updated all messages will be deleted after 13 days**