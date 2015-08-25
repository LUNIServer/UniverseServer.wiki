## Chat Commands

### Command syntax

* `/command` is just the command `command`
* `/command <param>` needs 1 parameter `param`
* `/command [<param>]` is an optional parameter
* `/command [<a> <b>]` is an optional group of parameters
* `/command (*|<param>)` has either a star or a `param` parameter
* `/command ('*'|<param>)` means exactly the same

In commands, the parameters are seperated by spaces. If you need to include spaces in your parameter (e.g. for a text message), you can enclose it like such `"<text_with_spaces>"`. If you need a string with quotation marks, just use `""<text>""`.

### Command list (incomplete)

| Syntax | Purpose |
| ------ | ------- |
| `/help [<command>]` | displays a list with some commands, or help for the specified command |
| `/tp <zoneid>` | teleports the player to the specified zone |
| `/ot [<x> <y> <z>]` | teleports inside of the world |
| `/popup ('*'|'#'|<name>) <message> [<title>] `| displays a mythran message to all in zone/me/player with that name |

### Examples

* `/tp 1200` to get to Nimbus Station
* `/ot 0 0 0` to get to the map origin