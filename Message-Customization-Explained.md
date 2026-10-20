## Message Customization
How messages are shown and which information is provided with them can be adjusted for both private and public feeds.

## Public Message Customization
Public messages are meant for **public viewing**, for example in a community discord server.

| **Settings Name**  | **Additional Information** |
| ------------- | ------------- |
| Will use the default Discord Bridge Icon for the Webhook Avatar | Discord webhooks can enforce a specific avatar. In this case it would be the Discord Bridge logo. If you want to set your own avatar you need to first disable this setting. |
| Will increase the maximum size of the body preview text | The app will add body text to messages if they exist, if you feel like more text would be better for your use case this setting can increase it. |
| Show a preview image even if a post is marked as **NSFW** | If the post is marked as **NSFW** and this setting is **disabled** it will **not** show the image |
| Show a preview image even if a post is marked as a **Spoiler** | If the post is marked as **Spoiler** and this setting is **disabled** it will **not** show the image |
| Show a preview of the post text even if a post is marked as **NSFW** | If the post is marked as **NSFW** and this setting is **disabled** it will **not** show the body text. It will instead be replaced to inform users why it is hidden |
| Show a preview of the post text even if a post is marked as a **Spoiler** | If the post is marked as **Spoiler** and this setting is **disabled** it will **not** show the body text. It will instead be replaced to inform users why it is hidden |
| Show the name of the Author in public posts | The messages will, if enabled, also show the name of the post Author |
| Show the selected post flair in public posts | This will add the post flair, if one is assigned to the post, to the message |
| Show the content warning (Spoiler|NSFW) in public posts | If enabled it will add a "Content Warning:" to the post message |

## Private Message Customization
Private messages are meant for moderator only discord channels, as they can contain sensitive information not meant to be viewed by the public.

| **Settings Name**  | **Additional Information** |
| ------------- | ------------- |
| Will use the default Discord Bridge Icon for the Webhook Avatar | Discord webhooks can enforce a specific avatar. In this case it would be the Discord Bridge logo. If you want to set your own avatar you need to first disable this setting. |
| Will increase the maximum size of the body preview text | The app will add body text to messages if they exist, if you feel like more text would be better for your use case this setting can increase it. |
| Add an Author button which links to the reddit profile |  This button will directly open the author profile in reddit |
| Add a button to open a user profile in Arctic-Shift | This button will open your browser with arctic shift setup to view reddit history of the author |
| Add the account age of the author to the messages | This will add the age of the authors account to the messages. It is displayed in years and days |
| Add the applied flair of the author to the message | This will add the author flair to the message, useful if you allow custom flairs |
| Add the post flair to the message | This will add the Post Flair to the message |
| Add the total Karma of the Author. | This will add the total Karma of the author to the message, this will be shown as Total: (Karma) |
| Add the post (link) Karma of the Author. | This will add the total post Karma of the author to the message, by default it is shortened to P: (Karma) |
| Add the comment Karma of the Author. | This will add the total comment Karma of the author to the message, by default it is shortened to C: (Karma) |
| Add the total Subreddit Karma of the Author.| This will add the total **Subreddit** Karma of the author to the message, this will be shown as Total: (Karma). **Subreddit Karma is the amount of Karma earned (or lost) in your subreddit** |
| Add the Subreddit post (link) Karma of the Author.| This will add the **Subreddit** post Karma of the author to the message, this will be shown as P: (Karma). |
| Add the Subreddit comment Karma of the Author.| This will add the **Subreddit** comment Karma of the author to the message, this will be shown as P: (Karma). |

## Message Translation

The translation system can be used to either adjust or change parts of the message text, or to fully swap out the language.

Any text inside double curly braces—like {{author}}—is a placeholder. The app automatically swaps these out with real data (usernames, counts, etc.) when the message is sent.

- **Don't Translate the Brackets:** Keep {{example}} exactly as written. Changing it to {{beispiel}} will break the link to the data.
- **Stick to the Defaults:** You can only use placeholders that are already present in the default English config for that specific field. If a field doesn't have {{karma}} by default, it means that data isn't available for that specific area.

Current default values:

    {
      "label_author": "**Author:** u/{{author}}",
      "label_author_public": "**Author:** {{modLabel}} {{author}}",
      "label_mod_distinguished": "**[🛡️ Moderator]**",
      "label_age": "**Age:** {{age}}",
      "label_user_flair": "**User Flair:** {{flair}}",
      "label_post_flair": "**Post Flair:** {{flair}}",
      "label_post_flair_public": "**Post Flair:** {{flair}}",
      "label_warning": "**Warning:** {{warning}}",
      "label_warning_public": "**Warning:** {{warning}}",
      "label_crosspost": "**Crosspost From:** [r/{{sub}}]({{url}})",
      "label_crosspost_public": "**Crosspost From:** r/{{sub}}",
      "label_reports": "**Reports:** {{count}} ({{reasons}})",
      "label_reports_count_only": "**Reports:** {{count}}",
      "label_removal_reason": "**Removal Reason:** {{reason}}",
      "label_banned": "⚠️ **(Banned)**",
      "label_meta_user": "**User:** u/{{user}}",
      "label_meta_status": "**Status:** {{status}}",
      "label_meta_id": "**ID:** {{id}}",
      "meta_separator": " • ",
      "karma_total": "Total: {{val}}",
      "karma_post": "P: {{val}}",
      "karma_comment": "C: {{val}}",
      "karma_global_header": "**Global Karma:**",
      "karma_sub_header": "**Subreddit Karma:**",
      "status_line_with_by": "**Status:** {{status}} • **Action:** {{action}} by {{user}}",
      "status_line_simple": "**Status:** {{status}} • **Action:** {{action}}",
      "state_approved": "✅ Approved",
      "state_removed": "🔴 Removed",
      "state_spam": "🔴 Removed (Spam)",
      "state_awaiting_review": "⏳ Awaiting Review",
      "state_deleted": "🗑️ Deleted",
      "state_live": "🟢 Live",
      "state_reported": "⚠️ Reported",
      "action_approved": "Approved",
      "action_removed": "Removed",
      "action_identified_spam": "Identified as Spam",
      "action_auto_removed": "Auto-Removed",
      "action_deleted_by_user": "Deleted by User/Reddit",
      "action_none": "None",
      "action_awaiting_review": "Awaiting Review",
      "text_hidden_nsfw_public": "*[Hidden due to potential NSFW content]*",
      "text_hidden_spoiler_public": "*[Hidden due to potential Spoilers]*",
      "text_comment_by": "Comment by {{author}}",
      "text_comment_by_public": "Comment by {{author}}",
      "title_locked": "**[🔒 Locked]**",
      "title_locked_public": "",
      "text_image_post": "_Image post_",
      "text_no_content": "No content.",
      "label_permalink_footer": "r/{{sub}} • <t:{{time}}:f>",
      "label_permalink_footer_public": "r/{{sub}} • {{time}}",
      "text_no_username": "Unknown User",
      "text_removed_silently_by_reddit_reason": "Item was silently removed or marked as spam by Reddit.",
      "text_removed_silently_by_reddit": "Reddit Filter",
      "poll_title": "**Poll:**",
      "poll_option": "- {{option}}",
      "poll_footer": "*Ends <t:{{time}}:R>*",
      "poll_footer_ended": "*Ended <t:{{time}}:R>*",
      "button_post": "Post",
      "button_post_public": "Post",
      "button_comment": "Comment",
      "button_comment_public": "Comment",
      "button_author": "Author",
      "button_arctic_shift": "Author A-S",
      "button_open_queue": "Open Queue",
      "button_open_modmail": "Open Modmail",
      "button_author_modmail": "User Profile",
      "modmail_new": "New Modmail",
      "modmail_replied": "Replied",
      "modmail_archived": "Archived",
      "modmail_new_reply": "New Reply",
      "modmail_subject_header": "{{subject}}",
      "modmail_mod_replied": "Moderator Replied: u/{{user}}",
      "modmail_user_replied": "User Replied: u/{{user}}",
      "modmail_no_subject": "(No Subject)",
      "modlog_title": "Mod Action: {{action}}",
      "modlog_moderator": "Moderator",
      "modlog_action": "Action",
      "modlog_target": "Target",
      "modlog_target_user": "Target User"
    }