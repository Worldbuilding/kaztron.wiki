# Introduction

The Word filter module is intended to be used as a moderating tool to watch the server for the use of certain words, expressions or other strings. The bot has two separate lists of strings to filter: for the `delete` list, the bot will auto-delete any messages matching words or expressions in the list and notify moderators in #bot_output or #mods (can be changed with a command), while for the `warn` list, the bot will simply notify moderators in #bot_output or #mods but not take action on the message.

The special character `%` will match a word boundary (any non-letter character - this means punctuation is considered, so don't worry about that!). Consequently, each word/expression in the list can be matched in four different ways:

* `foo` : Matches any sub-string `foo`, even if inside a word; for example, the words `foobar`, `zoboomafoo`, and `afoot` inside a message will all be caught.
* `%foo` : Matches any word that *starts* with `foo`. For example, `fooing` will match, but `zoboomafoo` will *not* match.
* `foo%` : Matches any word that *ends* with `foo`. For example, `zoboomafoo` will match, but `foobar` will *not*.
* `%foo%` : Matches whole words only.

You can also refer to the table below to see examples of which method will catch which sub-strings.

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