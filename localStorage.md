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
* hideZero: Hide notification counter in sidebar that are "0".
* postSubscriber: Settings for the extension "Post Subscriber".
* rebloggedToCommunity: Settings for the extension "Reblogged to Community".
* shortenSidebar: Shorten the expanded sidebar.
* tassel: Settings for Tassel.