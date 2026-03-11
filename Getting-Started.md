# Installing the App in your Subreddit

- To add an App to a subreddit you need to be a moderator with sufficient permissions.
- You can then add the app by going to the [App Page](https://developers.reddit.com/apps/discord-bridge) and pressing "Add to community"
- This will install it in the selected Subreddit and will open the App settings shortly after.

# Basic Configuration

- To learn how to create a webhook URL, check out the official [Intro to Webhooks (Discord Support)](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)

- If you want to ping a specific user or role in custom messages you can use this format:
 	- User: `<@USER__ID>`
	- Role: `<@&ROLE__ID>`

- **Any feature will only become active once a valid Discord webhook URL is provided for that feed type.**

- **It is highly recommended to check out [Post Feeds Explained](https://github.com/laserman120/discord-bridge/wiki/Post-Feeds-Explained) before enabling a feed.**

- Pingable notification messages are **optional** and can be left empty if not desired.

# Important Wiki Pages

- For more information on item states please see [Message States Explained](https://github.com/laserman120/discord-bridge/wiki/Message-States-Explained)
- If you want to learn more about how to customize messages check out [Message Customization Explained](https://github.com/laserman120/discord-bridge/wiki/Message-Customization-Explained)
- For more information on the message types check out [Message Types Explained](https://github.com/laserman120/discord-bridge/wiki/Message-Types-Explained)

# Post Feed Setup Guide
The following is a quick overview over what settings to take a look at when first activating a message feed.
For even more information on how a specific feed works check out [Post Feeds Explained](https://github.com/laserman120/discord-bridge/wiki/Post-Feeds-Explained)

## Public New Post Feed
Used for community Discord channels.

1. Public New Posts Webhook URL: Paste your public channel link here.
2. Pingable Message (Public): Defaults to "New Post". Change this if you want to ping a specific Discord role (e.g., <@&ID>).
3. Public Message Configuration:
    - Show NSFW Images/Body: Decide if you want to show or hide previews for sensitive content.
    - Show Author: Toggle if the Redditor's name should appear in public posts.
    - Show Flair: Toggle if the post flair should be visible to the community.
    - Show Content Warning: Displays tags for Spoiler or NSFW status.

---

## Private New Post Feed
Used for internal mod-only tracking.

1. New Posts Webhook URL: Paste your private mod channel link here.
2. Private Message Configuration:
    - Show Author Age: Helps spot throwaway accounts instantly.
    - Karma Metrics: Toggle Link, Comment, or Subreddit-specific karma to gauge user reputation.
3. Profile Tools:
    - Show Arctic-Shift Button: Adds a button to view a user's history via Arctic-Shift.

---

## Removal Feed
Track why and how content is being removed.

1. Removals Webhook URL: Paste the link for removal notifications.
2. Custom Messages: You can change the text displayed for different removal types:
    - Moderator Removal Message: Human actions.
    - Automatic Removal Message: AutoMod/Filters.
    - Admin Removal Message: Reddit Staff.
    - Silent Removal Messages: Shadowbans/Spam Filter.
3. Defining Automatic: Under "Users treated as Automatic", select the bots you want to trigger the automatic style.
4. Ignore Lists: Use "Custom authors which removals will be ignored" to silence notifications for specific bot-accounts.

---

## Report Feed
Monitor reports on posts and comments as they happen.

1. Reports Webhook URL: Paste the channel link for new reports.
2. Pingable Report Message: Custom text sent with the notification (e.g., "New Report!").

---

## Moderation Queue Feed
A "one-look" solution for items currently pending in your mod queue.

1. Mod Queue Webhook: Paste the channel link where the queue stream will live.
2. Queue Messages: Separately define the pingable text for Reports vs Removals waiting in the queue.
3. Threshold Alerts: Use "Mod Queue Threshold Alerts (JSON)" to escalate pings (e.g., from @here to @everyone) based on the number of items waiting.
4. Mod Queue Button: Adds a button to the message that opens the Mod Queue directly in your browser.

---

## Mod Log and Abuse Prevention
Internal auditing and safety.

1. ModLog Webhook URL: Paste the link for modlog entries.
2. Filtered Actions: Use "Mod Log Actions to Notify" to select only the actions you care about to avoid channel clutter.
3. Custom Mod Log Messages: Use this JSON field to set specific alerts for high-priority actions like bans.
4. Mod Abuse Warning System:
    - Thresholds: Set the Action Threshold and Timeframe (Minutes).
    - If a moderator exceeds these limits for monitored actions, a warning is sent to the "Warning Webhook URL".

---

## ModMail
Bridge your modmail conversations.

1. Modmail Webhook URL: Paste the link for modmail messages.
2. Author Ignore: Use "List of users which ModMail messages will be ignored" to stop notifications from automated senders.

---

## Appearance and Branding
Make the messages match your subreddit theme.
- This is explained in more detail in: [Message Customization Explained](https://github.com/laserman120/discord-bridge/wiki/Message-Customization-Explained)