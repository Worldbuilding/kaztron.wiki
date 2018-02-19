The **WordFilter** cog is intended to be used as a moderating tool to watch the server for the use of certain words, expressions or other strings. The bot has two separate lists of filter strings:

* `delete` list: Any messages that match will be auto-deleted, and moderators are notified.
* `warn` list: Moderators are notified of the matching message, but no further action is taken.

Moderator notifications are output to either #mods or #bot_output. The output can be changed between these two channels with the `.filter switch` command.

## 1. Filter string syntax

Filters are always case insensitive.

The special character `%` will match a word boundary (any non-letter character - this means punctuation is considered, so don't worry about that!). Consequently, each word/expression in the list can be matched in four different ways:

* `foo` : Matches any sub-string `foo`, even if inside a word; for example, the words `foobar`, `zoboomafoo`, and `afoot` inside a message will all be caught.
* `%foo` : Matches any word that *starts* with `foo`. For example, `fooing` will match, but `zoboomafoo` will *not* match.
* `foo%` : Matches any word that *ends* with `foo`. For example, `zoboomafoo` will match, but `foobar` will *not*.
* `%foo%` : Matches whole words only.

You can also refer to the table below to see examples of which method will catch which sub-strings.

![](http://i.imgur.com/d4soa1X.png)

# Version 1.3 and later

For all sub-commands except `.filter switch`, you usually need to specify the filter type, either `del` (the auto-delete filter list) or `warn` (the warn-only filter list). You can also use the shorthand `w` or `d`.

All sub-commands support single-letter shorthand.

## 2. filter

## 2.1 list (shorthand: l)

Lists the current filters.

If `filter_type` is not given, lists all filters; otherwise, lists the specified filter.

**Usage**:
* `.filter list [filter_type]`
* `.filter l [filter_type]`

**Arguments**:
* `filter_type`: Optional. One of [`warn`, `del`, `w`, `d`]

**Users:** Moderators only

**Channels:** Mod and bot channels only

**Examples:**
* `.filter list` - Shows both auto-warn and auto-delete lists.
* `.filter list warn` - Shows warn filter list.
* `.filter list del` - Shows auto-delete filter list.
* `.filter l w` - Shows warn filter list (shorthand).

## 2.2 add (shorthand: a)

Add a new filter word/expression.

**Usage**:
* `.filter add [filter_type] [word]`
* `.filter a [filter_type] [word]`

**Arguments**:
* `filter_type`: One of `warn`, `del`, `w`, `d`
* `word`: The word or expression to filter. **If it has spaces, use quotation marks.** Use `%` at the beginning/end of the word to match word boundaries (otherwise substring matching is used).

**Users:** Moderators only

**Channels:** Mod and bot channels only

**Examples:**
* `.filter add warn %word%` - Adds "word" (as an exact word match) to the auto-warning list.
* `.filter add del "%pink flamingo%"` - Add "pink flamingo" (exact expression) to the auto-delete list.
* `.filter a w %talk` - Shorthand. Add "%talk" to the warning list - this will match any words that start with "talk".

## 3.3 rem (shorthand: r)

**Note: For v1.3b2 and earlier, the behaviour for the `rem` command (aliases `r` and `remove`) was as described under [rnum](#user-content-34-rnum).**

Remove a filter word/expression by word.

**Usage**:
* `.filter rem [filter_type] [word]`
* `.filter r [filter_type] [word]`
* `.filter remove [filter_type] [word]`

**Arguments**:
* `filter_type`: One of `warn`, `del`, `w`, `d`
* `word`: The word or expression to remove from the filter list. **If it has spaces, use quotation marks.**

**Users:** Moderators only

**Channels:** Mod and bot channels only

**Examples:**
* `.filter rem warn %word%` - Remove "%word%" from the auto-warning list.
* `.filter rem del "%pink flamingo%"` - Remove "%pink flamingo%" from the auto-delete list.


## 3.4 rnum

**Note: For v1.3b2 and earlier, this command was named `rem` (aliases `r` and `remove`) - see [rem](#user-content-33-rem-shorthand-r). The command name `rnum` did not exist.**

Remove a filter word/expression by list index.

**Usage**:
* `.filter rid [filter_type] [index]`

**Arguments**:
* `filter_type`: One of `warn`, `del`, `w`, `d`
* `index`: The index number of the filter to remove. You can get this index number using the `list` command.

**Users:** Moderators only

**Channels:** Mod and bot channels only

**Examples:**
* `.filter rem del 5` - Removes the 5th rule in the auto-delete filter.
* `.filter r w 3` - Shorthand. Removes the 3rd rule in the warning-only filter.

## 3.5 switch (shorthand: s)

Change the bot output channel for wordfilter warnings.

Switches between the configured filter warning channel and the general bot output channel (#mods and #bot_output at time of writing).

**Usage:**
* `.filter switch`
* `.filter s`

**Arguments:** None

**Ussers:** Moderators only

**Channels:** Mod and bot channels only


# Versions before 1.3

## 6.1 Add to Auto-Delete Filter

This command will add the desired string to the auto-delete filter.

**Command:** filter

**Modifier:** ad

**Usage:** Standard, followed by modifier and desired string.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To add the string _foo_ to the auto-delete list, send the message `.filter ad foo` to any channel.

## 6.2 Add to Auto-Warn Filter

This command will add the desired string to the auto-warn filter.

**Command:** filter

**Modifier:** aw

**Usage:** Standard, followed by modifier and desired string.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To add the string _foo_ to the auto-warn list, send the message `.filter aw foo` to any channel.

## 6.3 Delete From Auto-Delete Filter

This command will delete the desired string from the auto-delete filter. First see the list of filtered words with `.filter list delete` and note the list number of the string you want to remove.

**Command:** filter

**Modifier:** rd

**Usage:** Standard, followed by modifier and desired string's list number.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To delete the string _foo_ from the auto-delete list, note the list number in `.filter list delete` and send the message `.filter rd [list_number]` to any channel.

## 6.4 Delete From Auto-Warn Filter

This command will delete the desired string from the auto-warn filter. First see the list of filtered words with `.filter list warn` and note the list number of the string you want to remove.

**Command:** filter

**Modifier:** rw

**Usage:** Standard, followed by modifier and desired string.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To delete the string _foo_ from the auto-warn list, note the list number in `.filter list warn` and send the message `.filter rw [list_number]` to any channel.


## 6.3 List Delete Filter

This command will show which strings are currently filtered for deletion by the bot.

**Command:** filter

**Modifier:** list delete

**Usage:** Standard, followed by modifier.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To list the currently filtered strings for deletion send `.filter list delete` to any channel.


## 6.4 List Warn Filter

This command will show which strings are currently filtered for warning by the bot.

**Command:** filter

**Modifier:** list warn

**Usage:** Standard, followed by modifier.

**Channels:** Any

**Usable By:** Moderator only.

**Example:** To list the currently filtered strings for warning send `.filter list warn` to any channel.