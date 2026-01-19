## State explanation
Each message sent by Discord Bridge has a certain state.

A state represents the current state of an item on reddit, for example removed, approved or deleted. If the item on reddit is removed, the state of the discord message will change with it.

This page will go over each state, explain what they mean as well as when they will occur.

An "Item" is anything that can have a state, meaning it can be a post, comment, modmail or similar.

## Default Message States
| **State Name**  | **Appearance Information** | **Additional Information** |
| ------------- | ------------- | ------------- |
| Live  | Occurs on posts on which no moderatory action was taken | This is generally the default state an item is in |
| Approved | Occurs when the item has been approved by a moderator | This is generally an indicator of an item that was manually reviewed |
| Removed | Occurs when the item has been removed for any reason | This can both occur due to manual or automatic removal |
| Deleted | Occurs when the item has been deleted | Deletions can be performed by the author of the item or by reddit |
| Spam | Occurs if the item has been marked as Spam | This can be done manually or automatically due to filters |
| Awaiting Review | Occurs when an item is filtered automatically | This generally occurs due to automod filtering an item for review |
| Unhandled Report | Occurs when an item is reported for any reason | This can occur due to automatic or manual reports on an item|

## Mod Mail States
|  | **Mod Mail Exclusive States** |  |
| ------------- | ------------- | ------------- |
| New Mod Mail | This state will be used for **new** modmail conversations | If the user is replying to an older conversation the New Reply state will be used |
| Answered Mod Mail | This state is set when a moderator has replied to the conversation | |
| New Reply | This state is set when the user replies to an already handled (answered or archived) conversation | |
| Archived | If a conversation is archived it will be marked as such, marking it as handled | The archival check only runs on intervals, so it will not update immediately |