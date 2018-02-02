This command posts images asking users to talk about worldbuilding. It is intended for moderator intervention when discussion veers off-topic in a worldbuilding channel.

If used without arguments, this command picks a random image. If the optional `ID` argument is provided, the given image is returned. The actual list may change over time, check the bot and try out the indices to see what images are available (if you use an invalid index, e.g. too high a number, the bot will tell you what the valid index range is).

**Usage:** `.wb [ID]`

**Arguments:**
* `ID`: Optional. `int` >= 0. The ID of the image to retrieve.

**Channels:** Any

**Usable By:** Moderator Only

**Example:**
* `.wb` - Random image.
* `.wb 3` - Shows the image at index 3 (the 4th image in the list).