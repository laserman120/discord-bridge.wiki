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

	![Basic Setup Example](https://raw.githubusercontent.com/laserman120/discord-bridge/7911dd9c27a6d9ef20fcf38abfcb6830af0aeb52/assets/Settings.png)

- Embed colors can be customized by providing a hex color code (eg. #FF0000 for red). If left empty a default color will be used.
- These colors represent the state of an item, for example a new post will use the "Live" color, while a removed post will use the "Removed" color.
- For more information on item states please see [Message States Explained](https://github.com/laserman120/discord-bridge/wiki/Message-States-Explained)

	![Embed Color Customization](https://raw.githubusercontent.com/laserman120/discord-bridge/7911dd9c27a6d9ef20fcf38abfcb6830af0aeb52/assets/SettingsAppearance.png)