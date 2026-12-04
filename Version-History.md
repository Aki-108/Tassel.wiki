# 2026
**V1.10.15 - 04 Dec 2026**
* Updated Fort Archive to V1.13
  * Fixed a bug with downloading community posts with only one page

**V1.10.14 - 04 Dec 2026**
* Updated Fort Archive to V1.12
  * Added the ability to restart loading of community posts
  * Added more logging

**V1.10.13 - 01 Dec 2026**
* Updated Fort Archive to V1.11
  * Added logging to loading communities
  * Changed formatting for messages

**V1.10.12 - 22 Nov 2026**
* Updated Fort Archive to V1.10
  * Added collapsible sidebar
  * Added archiving of messages
  * Added displaying of community name to community posts
  * Added estimated downloading time
  * Fixed a bug with empty images
  * Fixed a bug with displaying comments on community posts
  * Improved loading time

**V1.10.11 - 16 Nov 2026**
* Updated Fort Archive to V1.9
  * Fixed a bug with handling images without file types
  * Fixed a bug with embeds in Chromium

**V1.10.10 - 15 Nov 2026**
* Updated Fort Archive to V1.8
  * Added support for multi-tag searching
  * Fixed a bug for processing image paths
  * Changed how loading of community posts is handled

**V1.10.9 - 09 Nov 2026**
* Updated Fort Archive to V1.7
  * Added support for community posts
  * Changed download restrictions to be optional

**V1.10.8 - 08 Nov 2026**
* Updated Fort Archive to V1.6
  * Restricted downloading of images to Pillowfort and Tumblr
  * Changed how images without file-type extensions are handled

**V1.10.7 - 05 Nov 2026**
* Updated Fort Archive to V1.5
  * Changed how image sources are handled
  * Fixed a bug, where some avatars didn't load
  * Fixed a bug, where a self-reblog didn't show comments
  * Fixed a bug, where only downloading a specific page-range threw an error

**V1.10.6 - 02 Nov 2026**
* Updated Fort Archive to V1.4
  * Added the option to not archive photos
  * Added original/reblog filtering to the archive

**V1.10.5 - 01 Nov 2026**
* Updated Fort Archive to V1.3
  * Added downloading of every avatar, not just your own
  * Fixed a bug caused by embeds, that broke the whole archive
  * Fixed a bug that caused some images not to display

**V1.10.4 - 21 Oct 2026**
* Updated Fort Archive to V1.2
  * Fixed icon colors in the fort download
  * Fixed a typo
* Updated Post Charts to V1.7
  * Removed funding charts

**V1.10.3 - 20 Oct 2026**
* Hot-fix of Tassel to load again, after the Invite and Donation buttons have been removed

**V1.10.2 - 12 Sep 2026**
* Updated Fort Archive to V1.1
  * Added Fort Downloader

**V1.10.1 - 28 Jun 2026**
* Updated JSON Manager to fix loading modal data

**V1.10.0 - 16 May 2026**
* Added a search bar to the extension list
* Added the ability to expand the Tassel modal
* Updated Added Accessibility to V1.3
  * Fixed missing "remove style" icon
* Updated Advanced Blacklist to V1.12
  * Fixed missing "blacklist post" icon
* Updated Tagging Tools to V2.9
  * Added a list to edit the tag database
  * Added support for updating the tag database when drafting/queuing/scheduling posts
  * Fixed text overflow for long tag suggestions
  * Fixed missing "community tag" icon
  * Fixed mission "related tag" icon

**V1.9.1 - 06 May 2026**
* Updated Post Charts to V1.6
  * Added new charts to analyse feeds
* Updated Advanced Blacklist to V1.11
  * Added support for Post Charts
* Updated User Muting to V1.9
  * Added support for Post Charts
* Updated Image Censor to V1.3
  * Added support for Post Charts
* Updated Tagging Tools to V2.8
  * Improved how default tags are handled
* Updated Note Details to V2.13
  * Fixed a bug in note highlighting in Chromium
* Updated Time Format to V1.10
  * Fixed mouse inputs for the settings

**V1.9.0 - 26 Apr 2026**
* Updated User Muting to V1.8
  * Added an alert for muting a user multiple times
* Updated Tagging Tools to V2.7
  * Changed that tags now also get added to the database when editing an existing post
  * Changed that related tags are now capped to 50
  * Fixed tag suggestions showing up twice
* Updated Time Format to V1.9
  * Changed the tool-tip formatting
* Updated Advanced Blacklist to V1.10
  * Minor optimizations
* Updated Added Accessibility to V1.2
  * Fixed a bug where the text body would disappear when editing a post
  * Fixed a Pillowfort bug where the alt-text would clear when editing a post
* Updated Post Subscriber to V3.2
  * Fixed a bug with drafts
* Updated Note Details to V2.12
  * Fixed a bug with drafts
  * Fixed highlighting of new notifications
* Changed the navigation in the Tassel modal from a horizontal scroller to a drop-down on small screens
* Fixed a bug that broke "Remember Privacy Settings"

**V1.8.4 - 19 Apr 2026**
* Updated Added Accessibility to V1.1
  * Added support for dark-mode
  * Added the option to disable alt-text changes
* Updated Post Charts to V1.5
  * Added a chart for the funding progress in the sidebar
  * Added a chart for the funding progress on the donation page
* Updated User Muting to V1.7
  * Added the option to completely hide comments
  * Fixed a bug that threw an error on the last comment of a post
* Fixed a styling issue in Post Subscriber, where the button to close the modal wasn't visible on mobile

**V1.8.3 - 19 Apr 2026**
* Reverted most changes, that were planed for the last update, after bugs occurred in Chromium

**V1.8.2 - 19 Apr 2026**
* Added the option to left-align the post text body

**V1.8.1 - 05 Apr 2026**
* Fixed a bug that caused the last extension updates not to go through

**V1.8.0 - 05 Apr 2026**
* Changed the way extensions load
* Updated Added Accessibility to V1.0
  * Added the feature to remove a forts theme
* Updated Collapsible Threads to V1.7
  * Fixed a bug that caused the button not to show up
* Updated Tagging Tools to V2.6
  * Added the feature to suggest tags when editing a community posts tags
* Updated Time Format to V1.8
  * Fixed a bug with formatting comments
* Updated JSON Manager to reload comments when clicking the "load more replies" button

**V1.7.7 - 22 Mar 2026**
* Updated Sidebar Counts to V2.0
  * Changed the code to use JSON Manager instead of pulling the data itself
  * Removed the stand-alone local storage item
* Updated Tagging Tools to V2.5
  * Added an informational text for reblogging a post, telling you if the post has recently been reblogged to that community
* Updated JSON Manager to load the first page of reblogs of a post when opening the reblog modal

# 2025
**V1.7.6 - 25 Oct 2025**
* Fixed a bug where the backdrop of the hamburger-menu-sidebar would be on when it should be off

**V1.7.5 - 03 May 2025**
* Added Moderation Aid V0.1
* Added support for file-selection when importing settings
* Fixed a bug in JSON Manager for loading empty communities

**V1.7.4 - 25 Mar 2025**
* Added the appearance option to automatically expand grouped notifications
* Updated Advanced Blacklist to V1.9
  * Added blocking of multi-word-phrases in the post body
* Updated Tagging Tools to V2.4
  * Fixed a bug where broken data would permanently break the extension
  * Fixed a bug where the icon of the "copy tags" button would not display properly on some devices
* Fixed a bug of JSON Manager with loading posts of a search after the first page

# 2024
**V1.7.3 - 30 Dec 2024**
* Updated Tagging Tools to V2.3
  * Added the option to replace the drop down of communities to reblog to with a search field
  * Added the option to move the community selection in the post editor to the bottom
  * Added the option to display a second row of tag suggestions
  * Added "community tags" to the suggestions, which are the pinned tags of the community you're posting to
  * Added "related tags" to the suggestion, which are tags that you previously used together with tags you've already entered
  * Added "original tags" to the suggestion, which are the tags the post author used
  * Added the debug-mode feature to show the ranking of a suggested tag
  * Fixed a bug where reblogging ones own posts would automatically put a comma into the empty tags list
  * Fixed a bug where opening and closing the community rules in the reblog modal would break scrolling

**V1.7.2 - 08 Dec 2024**
* Updated Post Subscriber to V3.1
  * Added sorting to the subscription list
* Updated Note Details to V2.11
  * Added the option to highlight new notification
* Updated Tagging Tools V2.2
  * Fixed a bug where tags copied from the original post would be overwritten with suggested tags

**V1.7.1 - 19 Oct 2024**
* Updated Collapsible Threads to V1.6
  * Added settings to remove Pillowforts native Buttons "Collapse all replies to this comment" and "Scroll to root comment"
* Fixed sidebar alignment of the Post Subscriber item
* Renamed Reblogged to Community to Note Details
  * Removed the feature of showing where a post has been reblogged to as this is now native to Pillowfort

**V1.7.0 - 28 Sep 2024**
* Added settings to change the order of the post footer items
* Updated Added Accessiblity to V0.3
  * Fixed a bug for editing empty posts
* Updated Fort Archive to V1.0 (no changes)
* Updated Post Subscriber to V3.0
  * Added debug mode
  * Updated how menus are loaded
  * Fixed visiblity of the "new" marker for small screens
  * Fixed wrong icon colors on forts
  * Fixed bug of having negative unread comments
* Updated Time Format to V1.7
  * Added activity timestamp
  * Added debug mode
  * Updated how data is loaded
* Updated User Muting to V1.6
  * Added muting of only NSFW post
  * Added debug mode

**V1.6.4 - 21 Sep 2024**
* Updated Added Accessibility to V0.2
  * Fixed a bug that broke the photo post editor

**V1.6.3 - 21 Sep 2024**
* Added Added Accessibility V0.1
* Added a debug mode
* Updated Time Format to V1.6
  * Fixed a bug with the [year] unit
* Updated JSON Manager to make loading of various feeds more reliable
* Changed Tagging Tools
  * Removed the ability to sort the community list when composing a post - This is now a native Pillowfort feature

**V1.6.2 - 07 Apr 2024**
* Updated Collapsible Threads to V1.5
  * Added widening of comments
* Updated Time Format to V1.5
  * Fixed formating on the drafts page
  * Removed relative timestamps in the 'weeks' format
* Updated JSON Manager to fix Tagging Tools on permalink pages

**V1.6.1 - 11 Mar 2024**
* Updated Time Format to V1.4
  * Fixed the relative time for post older than two years

**V1.6.0 - 10 Mar 2024**
* Added appearance options to remove individual parts of the sidebar
* Updated Post Charts to V1.4
  * Added the 'Likes by Source' chart
* Updated Read This to V1.4
  * Fixed a bug with the post-view-modal and reblog-modal
* Updated Tagging Tools to V2.1
  * Fixed a bug that caused the 'Rules' button to appear multiple times
* Fixed a JSON Manager bug with the post-view-modal and reblog-modal

**V1.5.23 - 02 Mar 2024**
* Updated Reblogged to Community to V2.9
  * Fixed formating of likes list
* Updated Tagging Tools to V2.0
  * Added sorting of communities of reblog-to list
  * Added modal for community rules
  * Fixed Copy-Tags icon
  * Fixed styling issue in dark-theme
* Updated Time Format
  * Fixed default formating of like notes

**V1.5.22 - 25 Feb 2024**
* Updated Time Format to V1.2
  * Fixed a bug for converting numbers to strings

**V1.5.21 - 19 Feb 2024**
* Added URL parameter to link to extension setting page
* Updated Fort Archive to V0.6
  * Added cache for loaded pages, to speed up loading times and time jumps
* Updated Time Format to V1.1
  * Added option to format post date tooltip
  * Fixed unintentional formating of queue and schedule times
  * Fixed unintentional formating of non-key characters in the format setting
  * Fixed loading on permalink pages for reblogs
* Updated Reblogged to Community to V2.8
  * Fixed a bug that broke the loading of like sources
* Updated Read This to V1.3
  * Fixed a bug that boke the feature of shortening long posts

**V1.5.20 - 17 Feb 2024**
* Added Time Format V1.0
* Added Queue and Schedule support for JSON Manager
* Added a cap to load tries for loading lists of users in JSON Manager
* Updated Icon URLs for Tassel, Advanced Blacklist, Fort Archive, Lightbox

**V1.5.19 - 10 Feb 2024**
* Fixed Tassel button position in the expanded sidebar
* Updated Hide Numbers to V1.1
  * Added Hide Queue Count
* Updated Post Subscriber to V2.10
  * Fixed button position in the expanded sidebar

**V1.5.18 - 28 Jan 2024**
* Updated User Muting to V1.5
  * Fixed a bug that caused no muting of original posts

**V1.5.17 - 07 Jan 2024**
* Added options to export and import Tassel settings
* Updated how bottom permalinks are generated
* Updated Fort Archive to V0.4
  * Added progress bar for loading jump-to-navigation
  * Reverted month order change from V0.3
* Updated User Muting to V1.4
  * Removed blocking of posts on the authors fort
* Updated JSON Manager to consider progomaö/reblogs post filtering when fetching fort data

**V1.5.16 - 04 Jan 2024**
* Updated Advanced Blacklist to V1.7
  * Updated tag links: Original tags in a community now link to a tag search in that community, instead of a site wide search
* Updated Reblogged to Community to V2.7
  * Updated tag links: Tags of a reblog to a community now link to a tag search in that community, instead of a search in the rebloggers fort
* Updated User Muting to V1.3
  * Fixed a bug where an error was thrown when visiting a community you are not following

**V1.5.15 - 03 Jan 2024**
* Updated Fort Archive to V0.3
  * Added a function to find the last non-empty page
  * Updated the jump-to-function to find non-existing dates
  * Fixed order of months

**V1.5.14 - 02 Jan 2024**
* Updated styling of the Tassel modal and Tagging Tools to not be affected by fort styles

# 2023
**V1.5.13 - 30 Dec 2023**
* Updated Post Charts to V1.3
  * Changed the charts to start at the publishing date, not the creation date
* Updated Tagging Tools to V1.6
  * Added automatic sorting of stored tags
  * Added a "Manage" section in the settings to remove rarely used tags
  * Changed the layout of the settings
* Updated User Muting to V1.2
  * Added a filter to not block any posts in communities moderated by oneself
* Updated JSON Manager to load data of followed communities

**V1.5.12 - 29 Dec 2023**
* Updated User Muting to V1.1
  * Fixed a bug where the button to a new line of users would clear all entered data

**V1.5.11 - 28 Dec 2023**
* Added Keyboard Shortcuts V0.1
* Added User Muting V1.0
* Updated Fort Archive to V0.2
  * Added support for tag search, original posts, reblog filtering
  * Added chronological reverse
  * Added loading on up scroll
* Updated Read This to V1.2
  * Fix undefined error
* Updated Tagging Tools to V1.5
  * Added original tags to suggestions
  * Removed database update on draft save
* Updated Advanced Blacklist to V1.6
  * Added the option to hide the Blacklist Post button
* Updated JSON Manager to work on /reblog/ pages

**V1.5.10 - 27 Nov 2023**
* Added a JSON editor to Tassel
* Updated Advanced Blacklist to V1.5
  * Updated the "Remove untagged Posts" option to distinguish between following and not following
* Updated Sidebar Counts to V1.0
  * Added filtering of deleted users
* Updated JSON Manager to include lists for follower/following/mutual users

**V1.5.9 - 12 Nov 2023**
* Updated Advanced Blacklist to V1.4
  * Added "Remove untagged Posts" option
* Updated Reblogged to Community to V2.6
  * Made loading more reliable
* Added Version History link to About Page

**V1.5.8 - 07 Nov 2023**
* Updated Image Censor styling to not blur the play button

**V1.5.7 - 05 Nov 2023**
* Added Hide Numbers V1.0
* Updated Post Subscriber to V2.9
  * Added support for Hide Numbers
* Updated Tagging Tools to V1.4
  * Added support for drafts
* Updated JSON Manager to support drafts
* Removed the setting 'Hide 0 Notification Counter'

**V1.5.6 - 30 Oct 2023**
* Updated Image Censor to V1.2
  * Changed the Play-Icon
* Updated Advanced Blacklist to V1.3
  * Added ARIA-labels
  * Added compatibility with Read This
  * Changed the way HTML elements are handled to be more reliable
* Updated Read This to V1.1
  * Added compatibility with Advanced Blacklist

**V1.5.5 - 30 Oct 2023**
* Added bottom permalink to the post modal
* Changed the way styles load (non-extension styles)

**V1.5.4 - 03 Oct 2023**
* Improved HTML structure
* Added Read This V1.0
* Added Fort Archive V0.1

**V1.5.3 - 25 Sep 2023**
* Updated Sidebar Counts to V0.4
  * Fixed the stops-at-20 issue, where numbers would stop counting at some multiple of 20

**V1.5.2 - 21 Sep 2023**
* Fixed an Image Censor bug that caused NSFW images in the text body to not be blurred

**V1.5.1 - 20 Sep 2023**
* Added Sidebar Counts V0.3 by optimists-inbound
* Removed the Sidebar Backdrop Fix from V1.4.6 because it was causing more problems than solving them

**V1.5.0 - 10 Sep 2023**
* Added "third-party" label for extensions
* Improved the Tassel modal layout for mobile
* Updated Post Charts to V1.2
  * Fixed x-axis formatting
* Updated Post Subscriber to V2.8
  * Improved the subscriptions modal layout for mobile

**V1.4.10 - 09 Sep 2023**
* Updated Image Censor to V1.1
  * Added pauseable GIFs
* Updated Post Charts to V1.1
  * Fixed the script from trying to load on every site.

**V1.4.9 - 02 Sep 2023**
* Added Image Censor V1.0
* Added Post Charts V1.0
* Updated JSON Manger to also load comments
* Updated Advanced Blacklist to V1.2
  * Added compatibility with Image Censor
* Fixed styling in Post Subscriber where the subscribe button always appeared pink in Dark-Mode
* Removed "Blur NSFW Images" from Tassel

**V1.4.8 - 06 Aug 2023**
* Added "Hide Avatar Frames" to Tassel
* Added "Add Permalink to Post-Footer" to Tassel
* Added "Remember Privacy Settings" to Tassel
* Fixed the Tassel sidebar icon color in forts
* Updated Collapsible Threads to V1.4
  * Fixed the icon color in forts and in dark-mode

**V1.4.7 - 30 Jul 2023**
* Added missing styles for NSFW Blur

**V1.4.6 - 29 Jul 2023**
* Added "Blur NSFW Images" to Tassel
* Added JSON Manager
* Updated Reblogged To Community to V2.5
  * Changed to use JSON Manager
* Updated Post Subscriber to V2.7
  * Changed to use JSON Manager
* Updated Tagging Tools to V1.3
  * Changed to use JSON Manager
* Updated Advanced Blacklist to V1.1
  * Changed to use JSON Manager
* Fixed a Pillowfort Bug where the Sidebar Backdrop would block the page on small screen widths

**V1.4.5 - 18 Jun 2023**
* Updated Post Subscriber to V2.6
  * Fixed a bug with the legacy modal that caused the modal to not close correctly, leaving the user unable to interact with the page.

**V1.4.4 - 12 Jun 2023**
* Updated Post Subscriber to V2.5
  * Added support for older browsers
  * Changed styling to not be affected by fort styles

**V1.4.3 - 03 Jun 2023**
* Updated how Tassel loads styles
* Updated the dark-theme
* Added some accessibility support to Tassel
* Updated Post Subscriber to V2.4
  * Updated the Subscriptions-Modal to a whole new design
  * Added some accessibility support

**V1.4.2 - 07 May 2023**
* Updated Reblogged To Community to V2.4
  * Added the option to show tags in the reblog-tab
* Updated Tagging Tools to V1.2
  * Fixed a bug where the script tried to load even on pages that don't have any tag input
  * Added the option for default tags
  * Added the option to auto-copy tags when reblogging a post

**V1.4.1 - 18 Apr 2023**
* Added "Turn golden Icons blue" to Tassel
* Updated Post Subscriber to V2.3
  * Fixed a bug where the modal appeared behind the background after Pillowfort's Premium Update
* Updated styling for the same reason as the line above but for the Tassel modal

**V1.4.0 - 08 Apr 2023**
* Added "Sticky Icons" to Tassel
* Added "Sticky Toolbar" to Tassel
* Added "Sticky Comment Headers" to Tassel
* Added a selection and data-viewer to the localStorage reset
* Updated appearance of the extension list
* Updated Advanced Blacklist to V1.0
  * Added a "new line below" button
  * Changed position of header descriptions
  * Fixed a bug with opening blocked posts with their perma-link
* Updated Lightbox to V1.5
  * Fixed a bug with images with links
* Updated styling

**V1.3.2 - 10 Mar 2023**
* Added Tagging Tools V1.0

**V1.3.1 - 04 Mar 2023**
* Updated Advanced Blacklist to V0.5

**V1.3.0 - 12 Feb 2023**
* Updated the way every extension and Tassel interact with the local storage.

**V1.2.4 - 04 Feb 2023**
* Added Blocklist Annotations V1.1

**V1.2.3 - 29 Jan 2023**
* Added Collapsible Threads V1.2

**V1.2.1 - 28 Jan 2023**
* Added Advanced Blacklist V0.2

**V1.2 - 25 Jan 2023**
* Updated Post Subscriber to V1.7

**V1.1 - 19 Jan 2023**
* Updated styling

**V1.0 - 15 Jan 2023**
* Published Tassel V1.0

**V0.3 - 15 Jan 2023**
* Updated styling
* Added support for additional URL parameter

**V0.2 - 14 Jan 2023**
* Created Tassel
* Added Lightbox V1.4
* Added Post Subscriber V1.6
* Added Reblogged to Community V2.2
* Added 'Thanks' toast