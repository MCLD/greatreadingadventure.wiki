## Sending messages

These "messages" are picked up in the master page (`~/Layout/SRP.Master`) and handled there.

To send a text message to the user, the following Session variables can be used:

| Session variable                              | Value
| --------------------------------------------- | -------
| `Session[SessionKey.PatronMessage]`           | Text to show the user in a [Bootstrap alert](http://getbootstrap.com/components/#alerts) at the top of the page
| `Session[SessionKey.PatronMessageLevel]`      | The message level, use the `GRA.Tools.PatronMessageLevels` static class. Optional, defaults to success.
| `Session[SessionKey.PatronMessageGlyphicon]`  | The name of the [Glyphicon](http://getbootstrap.com/components/#glyphicons) to show in the alert - just the name after the `glyphicon-` will do, for example `"asterisk"` or `"plus"`. Optional.

To send a message about earned badges, set `Session[SessionKey.EarnedBadges]` to the result of the badge earning (the result from `GRA.SRP.Controls.AwardPoints` which is a string of pipe-separated badge IDs).