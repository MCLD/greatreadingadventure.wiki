## Page/control philosophy

Originally the code was deployed as pages and controls without any clear demarcation. During UX improvements, we've tried to set out an architecture of ASPX pages having a single top-level Bootstrap layout (the core of which is defined in `~/Layout/SRP.Master`) which ASCX user controls are placed into. Each ASCX user control provides its own Bootstrap layout. This should make it easy to move controls around on pages.

`Dashboard.aspx` provides an example of a three-column Bootstrap grid page that contains multiple ASCX controls.

## Sending messages

These "messages" are picked up in the master page (`~/Layout/SRP.Master`) and handled there.

### Text message

To send a text message to the user, the following Session variables can be used:

| Session variable                              | Value
| --------------------------------------------- | -------
| `Session[SessionKey.PatronMessage]`           | Text to show the user in a [Bootstrap alert](http://getbootstrap.com/components/#alerts) at the top of the page
| `Session[SessionKey.PatronMessageLevel]`      | The message level, use the `GRA.Tools.PatronMessageLevels` static class. Optional, defaults to success.
| `Session[SessionKey.PatronMessageGlyphicon]`  | The name of the [Glyphicon](http://getbootstrap.com/components/#glyphicons) to show in the alert - just the name after the `glyphicon-` will do, for example `"asterisk"` or `"plus"`. Optional.

### Earned badge pop-up

To send a message about earned badges, set `Session[SessionKey.EarnedBadges]` to the result of the badge earning (the result from `GRA.SRP.Controls.AwardPoints` which is a string of pipe-separated badge IDs).