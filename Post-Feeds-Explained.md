# General Overview

Discord Bridge features several types of post feeds, each can be enabled or disabled depending on your needs.

**A post feed becomes enabled when a valid discord webhook url is set for that feed.**

Some feeds have additional configurations which can be used to further customize them.

Below you can find information on each feed, their configurations and more details on how they function.


## Public New Post Feed

- This feed is designed to be used in **public discord servers**.
- Posts that are no longer public (removed, deleted, filtered) will have their messages **deleted**.
- Posts that were automatically filtered or removed will **not** show up in this feed at all.
- If a post becomes approved after being filtered or removed at any point, it will be **resent**.
- Public messages will **never show any information regarding moderation**.

![Public Message Example](https://github.com/laserman120/discord-bridge/blob/main/assets/Example_Public.png)
	
- To protect your discord community from potential spoilers or nsfw content you can configure how these cases should be handled.
![Public Message Settings](https://github.com/laserman120/discord-bridge/blob/main/assets/Settings_Public_Message_Configuration.png)
- For each case you can select if the image should be shown or hidden, as well as the content body, which is the text part of a post.

## New Post Feed

- This feed is designed to be used in **private moderator discord servers/channels**.
	- All new posts will be sent here, regardless of their state.
	- If a post is later removed or deleted, the message will update to reflect that.
	- It also contains moderatory information, including last action performed on that item, who performed that action and any removal reason provided if one exists.
	- This feed is ideal for keeping track of all new posts and their current state.

![Private Message Example](https://github.com/laserman120/discord-bridge/blob/main/assets/Example_Private.png)

## Removal Feed

- This feed will notify you of any removals that occur in your subreddit.
- Removal Types
	- There are 4 different removal types, each with their own pingable notification field:
		- Moderator Removal
		- Automatic Removal (AutoModerator)
		- Admin Removal (Similar to AdminTattler)
		- Silent Removals
	- It will specify the type of removal (Moderator, AutoModerator, Admin) as well as who performed the removal and any reason provided.
	- If a removal is later reversed (approved) the message will update to reflect that change.
	- Depending on which type of removal occured the message color as well as the pingable notification text will be chosen accordingly.

- This is an example for a post removed due to the Reputation Filter, as reddit is selected to be treated as automatic it will have its color and message set accordingly.

![Removal Example](https://raw.githubusercontent.com/laserman120/discord-bridge/refs/heads/main/assets/PortAutoRemovalReputationMasked.png)
		
- You can select which type of automated user is marked as "Automatic". So if you trust a removal by certain bots you can have them marked as moderator removals instead of automatic.
	- If you have an app that is capable of performing removals and you want to have those removals marked as automatic, you can simply add the app's username to the list.

![Removal User Selector](https://github.com/laserman120/discord-bridge/blob/main/assets/Settings_Removal_Automatic.png)
	

- You can also set moderator removals to ignored. This can be useful if you only want a notification for automatic removals. 
    - This setting will generally mute all removals which are not marked as automatic.
    - This setting will not skip spam removals, which are typically created from silent removals, you can disable those in the dedicated setting.

- The setting "Custom authors which removals will be ignored" can be used to ignore specific authors.
		- For example if you use a bot to automatically send messages you can set that bot to be ignored. If a moderator later on removes a comment or post by that bot, it will not create a notification.

- Notes regarding Admin Removals:
	- Admin removals are removals performed by reddit administrators, usually for rule violations of reddit itself.
	- These will only create a new message if the post/comment was not already removed by a moderator or automatically.
	- If a post/comment is already removed by a moderator or automatically, and then later removed by an admin, the message will update to reflect the admin removal instead of creating a new message.
	- This behavior is different from apps like AdminTattler, which will always show you that an admin removal occured, even if the post/comment was already removed.

- Notes regarding Silent Removals:
	- Silent removals can occur for various reasons, but are more commonly due to the account of the author being banned or shadow banned.
	- These removals do **not** create a ModLog entry or enter the ModQueue.
	- You can disable removal notifications for these, but the system will always scan for them.

## Report Feed

- This feed will notify you of any reports that occur in your subreddit.
	- It will specify what was reported (post or comment) and the reason provided.
	- If the reported item is later removed or deleted, the message will update to reflect that change.
	- Each report will generate its own message, so multiple reports on the same item will create multiple notifications.

![Report Example](https://github.com/laserman120/discord-bridge/blob/main/assets/Example_Report.png)

- You can also set report messages to self delete once handled, other messages for the same item will update their state, but the report itself will be deleted.

## Edit Feed

- This feed will notify you of any edits occuring on your subreddit.
	- Each edit will create a new message.
	- If there was a previous edit message, the old one will be deleted before a new one is posted.
	- Similar to other messages sent old messages will be deleted after ~2 weeks.

## Mod Mail Feed

- This feed will notify you of any new ModMail conversations as well as replies to existing conversations.
	- It will specify who sent the message (user or moderator) and the content of the message.
	- If a conversation is archived, the message will update to reflect that change.
	
| New Mod Mail Notification | The same notification after a moderator replied |
| :---: | :---: |
| ![New Mod Mail](https://github.com/laserman120/discord-bridge/blob/main/assets/Example_ModMail.png) | ![Replied by a moderator](https://github.com/laserman120/discord-bridge/blob/main/assets/Example_ModMail_Replied.png) |

- The pingable message will only be sent when a new message is created, not when a message is updated.

- You can set users which modmail messages will be ignored. 
	- This can be used to ignore bots that use modmail to perform specific actions.

- It is also possible to enable deletion upon handling. Messages will no longer update once a moderator replies or it becomes archived, instead the message will be deleted.

- You can also prevent this system from sending notification for Discord-Bridge related news or update notifications

## Mod Log Feed

- This feed will notify you of any ModLog actions that occur in your subreddit.
	- You can select which ModLog actions will trigger a notification, allowing you to mute less relevant actions.

	![Mod Log Selector](https://github.com/laserman120/discord-bridge/blob/main/assets/Settings_ModLog.png)
		
	- You can use the custom modlog message system to specify specific messages when specific mod actions occur.
	- For flexibility this is a json strcture, but you can use pings the same way as in other notification messages.

	![ModLog CustomMessages](https://raw.githubusercontent.com/laserman120/discord-bridge/62e9f69ec8b898da4d2ae03d7e42d886a126e6dd/assets/CustomModLogMessage.png)

	- Each entry requires:
		- action    -  The modlog action that will trigger this custom message.
		- message   -  The message to send when this action occurs.
 
## Moderation Queue Feed

- This feed will notify you of any item that has been moved into the Moderation Queue
	- If an item is removed from the Mod Queue as it has been handled the corresponding message will be deleted shortly after.
	- This system is intended as a one look solution to check the mod queue.

- The pingable message can be seperately changed for reports and removals.
    - These support {{count}} to be used as the current number of items in the queue

- You can use the Mod Queue Threshold Alerts to define certain thresholds at which different messages should be used.

Default Configuration:

    {
        "High_Volume": {
            "Threshold": 10,
            "Comparator": ">=",
            "Message_Removal": "⚠️ **Queue Alert! New Removal:** {{count}} unhandled waiting! @here",
            "Message_Report": "⚠️ **Report Alert! New Report:** {{count}} unhandled waiting! @here"
        },
        "Extreme_Volume": {
            "Threshold": 20,
            "Comparator": ">=",
            "Message_Removal": "🚨 **Extreme Queue Alert! New Removal:** {{count}} unhandled waiting! @here",
            "Message_Report": "🚨 **Extreme Report Alert! New Report:** {{count}} unhandled waiting! @here"
        }
    }

- Comparators available:
    - ">=" Greater than or equal to
    - ">"  Strictly greater than
    - "="  Exactly equal to
    - "<=" Less than or equal to
    - "<"  Strictly lesser than

- By default it is recommended to only stick to ">=", you can then easily setup the threshhold at which point it should change the message.

## Flair Watching Feed

- This feed will notify you of any posts or comments made by users with specific flairs, or posts with specific flairs.
	- To allow you an arbitrary amount of flairs to watch the configuration for this is in the form of a json configuration.
![Flair Watching Example](https://raw.githubusercontent.com/laserman120/discord-bridge/6ba749aa5069cde1a01995e2ab80a2b5d61bb42d/assets/FlairWatchingSettings.png)
	- Each entry requires:
		- flair        -  This is the text that a flair needs to include to trigger a notification.
		- post         -  If enabled, posts with this flair will trigger a notification.
		- comment      -  If enabled, comments made by users with this flair will trigger a notification.
		- webhook      -  The webhook URL to send notifications to.
		- publicFormat -  If enabled, the notification will be sent in the public format, removing any moderation information.

	![Flair Watching Example](https://raw.githubusercontent.com/laserman120/discord-bridge/6ba749aa5069cde1a01995e2ab80a2b5d61bb42d/assets/PostFlairWatching.png)
	- If a flair watch is set to public format, the notification will be deleted if the post/comment is no longer public (removed, deleted, filtered).

## Moderator Watching Feed

- This feed will notify you of any new posts or comments made by moderators.
	- You can set this to either react to posts/comments or both.

	![Moderator Watching System Settings](https://raw.githubusercontent.com/laserman120/discord-bridge/77d6e97da760a41b7a41fed36bafc1a07e25982c/assets/ModeratorWatchingSettings.png) 
	