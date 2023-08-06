This Wiki-Page is about everything that is stored in the localStorage.

# Guidelines
There are a few things that should be kept in mind when writing data to the localStorage for Tassel.
1. The key should be in lower camel case.
2. The key should start with "tassel".
3. The key should describe which extension uses it.
4. The value should always be in JSON and allow for more values to be added later on.

Use the key "tasselSettings" for all settings of any extension. But do not use it for values that are _not_ written by a user interaction.

# Stored Items
This chapter describes what keys and objects are currently in use.

## General Settings
Key: "tasselSettings"
* advancedBlacklist: Settings for the extension "Advanced Blacklist".
* blurNSFW: Blur media elements in a post flagged as NSFW.
* extensions: List of active extensions with a timestamp of activation.
* goldToBlue: Changes golden icons to blue.
* hideZero: Hide notification counter in sidebar that are "0".
* highlightComments: Flash a permalinked comment on load.
* noFrames: Hide avatar frames.
* nofity: List of which type of Tassel-Notification to display.
* postSubscriber: Settings for the extension "Post Subscriber".
* rebloggedToCommunity: Settings for the extension "Reblogged to Community".
* shortenSidebar: Shorten the expanded sidebar.
* showWIP: Display extensions that are still in development.
* stickyCommentHeader: Always keep the text-tools on screen.
* stickyIcons: Keep icons next to their post while scrolling.
* taggingTools: Settings for the extension "Tagging Tools".
* toastRead: Timestamp of the last read toast.

## Advanced Blacklist
Key: "tasselAdvancedBlacklist.blacklist"
* blacklist: Array of strings of blacklist words.
* whitelist: Array of strings of whitelist words.
* apply.tags: Boolean for checking words in the post tags.
* apply.body: Boolean for checking words in the post body.
* apply.id: Boolean for checking words in the post ID.
* apply.username: Legacy boolean for checking words in the username.
* hide: Boolean for hideing the post completly, instead of collapsing it.
* source: String for which community the post came from or who posted it.

## Blocklist Annotations
Key: "tasselBlocklistAnnotations.annotations"
* user: Name of the user the annotation is for.
* note: Content of the annotation.

## Post Subscriber
Post Subscriber stores its data in two different files: "tasselSettings" and "tasselPostSubscriber".
tasselSettings has the settings that are set by the user:

Key: "tasselSettings.postSubscriber"
* color: Accent color for the "new" marking on new comments.
* interval: Time between checking for updates in ms.
* loadingIndicator: Set to TRUE to use the loading spinnder in the sidebar.

Key: "tasselPostSubscriber"
* lastCheck: Last time the subscriptions have been checked for updates.
* subscriptions: Array of subscriptions.

Key: "tasselPostSubscriber.subscriptions"
* id: Post ID.
* visited: Last time the post was viewed.
* author: Name of the post author.
* title: Post title.
* timestamp: The time the post was created.
* edited: The time the post was edited.
* comments: Number of the total comments on the post.
* commentsSeen: Number of the comments on the last visit.

## Tagging Tools
Tagging Tools has no settings, so no entry in "tasselSettings". All of its data is stored in its own storage item.

Key: "tasselTaggingTools"
* tags: Array of objects.

Key: "tasselTaggingTools.tags"
* tag: String of a tag.
* count: Number of times the tag has been used.