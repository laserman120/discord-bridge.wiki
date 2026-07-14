## App Notification System
- This system can give you alerts about important information or updates regarding the app itself.
	- You can seperately select if you want to recieve update notifications and or news notifications.
	- The Mod Mail feed will by default also show update or news notifications. This can be toggled as well.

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

## Debug Settings
**These settings are NOT recommended to be used without being instructed to do so!**
- Pause Discord Bridge
	- This setting will, if enabled, prevent new events to be processed in any way.
	- Background tasks will continue to run.

- Send status report to modmail
	- This will create a debug report.
	- Once the message is sent it will go on a 10 minute cooldown before sending a new one.

- Wipe the event queue
	- This will completely wipe the queue system of the app.
	- Additionally the queue will be halted, similar to "Pause Discord Bridge" as long as this is active.
	- This process usually takes up to 3 minutes.

- Wipe all messages in Discord
	- Once enabled it will begin deleting messages from Discord, if it is possible to do so.
	- Additionally the queue will be halted, similar to "Pause Discord Bridge" as long as this is active.
	- Depending on the amount of messages this can take 10-30 minutes to complete. (40 messages per minute)