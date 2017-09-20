# Introduction

**THIS PAGE IS NOT FULLY UPDATED FOR v1.1.6**

String filter command family is intended to be used as a moderating tool to watch the server for the use of certain strings. Moderators are able to add strings to two seperate lists for auto-delete and auto-warn. The bot will delete any message that contains sub-strings that match with the auto-delete list, and post a log message to #bot_output, while it will only post a warning to #mods (or #bot_output depending on choice) if the sub-strings match with the auto-warn list.

This command also has four different methods for matching strings, as shown below;

* **foo** : This method will catch any message which contains the sub-string "foo"
* **%foo** : This method will catch any message which contains any sub-string that _starts_ with "foo"
* **foo%** : This method will catch any message which contains any sub-string that _ends_ with "foo"
* **%foo%** : This method will catch any message which contains any sub-strings that matches exactly with "foo"

You can refer to the table below to see examples of which method will catch which sub-strings.

![](http://i.imgur.com/d4soa1X.png)

# 6.1 Add to Auto-Delete Filter

This command will add the desired string to the auto-delete filter.

**Command:** filter

**Modifier:** ad

**Usage:** Standard, followed by modifier and desired string.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To add the string _foo_ to the auto-delete list, send the message `.filter ad foo` to any channel.

# 6.2 Add to Auto-Warn Filter

This command will add the desired string to the auto-warn filter.

**Command:** filter

**Modifier:** aw

**Usage:** Standard, followed by modifier and desired string.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To add the string _foo_ to the auto-warn list, send the message `.filter aw foo` to any channel.

# 6.3 Delete From Auto-Delete Filter

This command will delete the desired string from the auto-delete filter. First see the list of filtered words with `.filter list delete` and note the list number of the string you want to remove.

**Command:** filter

**Modifier:** rd

**Usage:** Standard, followed by modifier and desired string's list number.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To delete the string _foo_ from the auto-delete list, note the list number in `.filter list delete` and send the message `.filter rd [list_number]` to any channel.

# 6.4 Delete From Auto-Warn Filter

This command will delete the desired string from the auto-warn filter. First see the list of filtered words with `.filter list warn` and note the list number of the string you want to remove.

**Command:** filter

**Modifier:** rw

**Usage:** Standard, followed by modifier and desired string.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To delete the string _foo_ from the auto-warn list, note the list number in `.filter list warn` and send the message `.filter rw [list_number]` to any channel.


# 6.3 List Delete Filter

This command will show which strings are currently filtered for deletion by the bot.

**Command:** filter

**Modifier:** list delete

**Usage:** Standard, followed by modifier.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To list the currently filtered strings for deletion send `.filter list delete` to any channel.


# 6.4 List Warn Filter

This command will show which strings are currently filtered for warning by the bot.

**Command:** filter

**Modifier:** list warn

**Usage:** Standard, followed by modifier.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To list the currently filtered strings for warning send `.filter list warn` to any channel.