## Public Posts

These are types of messages that are intended to be **publicly accessible**.

They will **not** contain information about moderation and will **not** update to reflect state changes.

If an item is **removed** from reddit by any means the system will **delete** any public messages related to that item.

If a post is marked as Spoiler or NSFW and contains an image, the image will be marked as a spoiler in discord by default.

As an example:
* A post is created, a public message is sent.
* A moderator reviews the post and removes it for breaking a rule.
* The message in the public posts channel will now be deleted.

If the moderator would later on approve the post again, the system would send a new public post message.


## Normal Posts

Any message feeds that are not specifically marked as public, will contain additional information regarding moderation.

These messages will also update to reflect their latest changes.

Due to Reddits guidelines on deletions any posts or comments that are deleted will be marked as such in discord. This process will remove previously shown information, like the message body and or author.

## Summary
| Public Post Feed | Normal Post Feed |
|--|--|
| Will not show any moderation information | Will update to show the last action |
| Will be deleted if the post is removed | Will update to show the removal |
| Can hide information for Spoiler or NSFW posts | Will always show all post data |
| Will be deleted on post deletion | Will update to show deletion |

| Public Post Feed Example | Normal Post Feed Example |
|--|--|
| ![](https://github.com/laserman120/discord-bridge/blob/main/assets/Example_Public.png) | ![](https://github.com/laserman120/discord-bridge/blob/main/assets/Example_Private.png) |