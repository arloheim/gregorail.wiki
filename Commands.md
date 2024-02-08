At its core, GregoRail uses a range of commands to manage codes for minecarts and change the world around it based on those codes. The commands use a custom format for defining locations and querying codes, which are explained below the command overview.

# Commands

The available commands are divided into several commands: 

* **`/gregorail`** for administration commands.
* **`/gcart`** for managing properties of minecarts.
* **`/grail`** for changing the states of rails and block by querying properties of minecarts.
* **`/glocate`** for locating blocks and carts for debug purposes.

In turn, those commands contain subcommands, which are explained in the following sections.

## Administration – `/gregorail`

**`/gregorail reload`**

Reloads the configuration of the plugin, located in `plugins/GregoRail/config.yml`.

**`/gregorail version`**

Displays the current installed version and API version of the plugin.

**`/gregorail code list`**

Lists the currently defined display names for minecart codes.

**`/gregorail code set <code> <name>`**

Sets the display name for the specified minecart code.

* `code: string`: The code to assign the display name to. Codes can only use alphanumeric characters and underscores (`[A-Za-z0-9_]` if you speak regex). 
* `name: string`: The display name to use for the specified code. This parameter can contain spaces and uses the remainder of the parameters.

**`/gregorail code remove <code>`**

Removes the display name for the specified minecart code.

* `code: string`: The code to remove the display name from.

## Managing minecarts – `/gcart`

**`/gcart set <code> [location]`**

Sets the code for the nearest minecart at the specified location.

* `code: string`: The code to set to the minecart.
* `location: location` (optional): The location to use for selecting the nearest minecart. When omitted, the location of the command sender will be used. When the sender is a player riding a minecart, that minecart will be used in the command. The range of searching for minecarts can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

**`/gcart remove [location]`**

Removes the code for the nearest minecart at the specified location.

* `location: location` (optional): The location to use for selecting the nearest minecart. When omitted, the location of the command sender will be used. When the sender is a player riding a minecart, that minecart will be used in the command. The range of searching for minecarts can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

**`/gcart promptset <codes> [location]`**

Displays a prompt (using an inventory screen) to the nearest player that allows them to set a code to the nearest minecart at the specified location. When a code is selected from the options, the plugin executes `/gcart set <code> <location>` as if it were executed by that player.

* `codes: string`: The codes to display in the prompt that can be set to the minecart. Codes are separated by pipes, e.g. `Line1|Line2`.
* `location: location` (optional): The location to use for selecting the nearest minecart. When omitted, the location of the command sender will be used. When the sender is a player riding a minecart, that minecart will be used in the command. The range of searching for minecarts can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

**`/gcart speed <speed> [location]`**

Sets the speed multiplier for the nearest minecart at the specified location unconditionally.

* `speed: double`: The speed multiplier as a number between 0.0 and 4.0.
* `location: location` (optional): The location to use for selecting the nearest minecart. When omitted, the location of the command sender will be used. When the sender is a player riding a minecart, that minecart will be used in the command. The range of searching for minecarts can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

**`/gcart speedif <query> <speed> [location]`**

Sets the speed multiplier for the nearest minecart at the specified location only if that minecart matches the query.

* `query: query`: The query to match the nearest minecart against.
* `speed: double`: The speed multiplier as a number between 0.0 and 4.0.
* `location: location` (optional): The location to use for selecting the nearest minecart. When omitted, the location of the command sender will be used. When the sender is a player riding a minecart, that minecart will be used in the command. The range of searching for minecarts can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

## Managing rails and blocks based on minecarts – `/grail`

**`/grail switch <shape> <location>`**

Changes the shape of the rail block at the specified location unconditionally.

* `shape: string`: A valid [rail shape](https://minecraft.fandom.com/wiki/Rail?so=search#Block_states) for the rail block to change to.
* `location: location`: The location of the rail block to change. Rails, powered rails, detector rails and activator rails are supported. The range of searching for the nearest block for `@block` and `^block` formats can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

**`/grail switchif <query> <shape> <location>`**

Changes the shape of the rail block at the specified location only if a minecart matching the query was found.

* `query: query`: The query to match when searching for minecarts. The search for minecarts will **always initiate at the location of the command sender**, so not at the specified location parameter. The range of searching for minecarts can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).
* `shape: string`: A valid [rail shape](https://minecraft.fandom.com/wiki/Rail?so=search#Block_states) for the rail block to change to.
* `location: location`: The location of the rail block to change. Rails, powered rails, detector rails and activator rails are supported. The range of searching for the nearest block for `@block` and `^block` formats and the range of searching for minecarts can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

**`/grail block <material> <location>`**

Changes the material of the block at the specified location unconditionally.

* `material: string`: The [ID of a block material](https://minecraftitemids.com/types/material) for the block to change to.
* `location: location`: The location of the block to change. The range of searching for the nearest block for `@block` and `^block` formats can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

**`/grail blockif <query> <material> <location>`**

Changes the material of the block at the specified location only if a minecart matching the query was found.

* `query: query`: The query to match when searching for minecarts. The search for minecarts will **always initiate at the location of the command sender**, so not at the specified location parameter. The range of searching for minecarts can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).
* `material: string`: The [ID of a block material](https://minecraftitemids.com/types/material) for the block to change to.
* `location: location`: The location of the block to change. The range of searching for the nearest block for `@block` and `^block` formats can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

## Debugging locations – `/glocate`

**`/glocate block <location>`**

Locates the nearest block from the specified location. This command is useful for debugging if a `@block` or `^block` location resolves to the correct block.

* `location: location`: The location to use for selecting the nearest block. The range of searching for the nearest block for `@block` and `^block` formats can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

**`/glocate cart <location>`**

Locates the nearest minecart from the specified location. This command is useful for debugging if a `@block` or `^block` location resolves to the correct minecart.

* `location: location`: The location to use for selecting the nearest minecart. The range of searching for the nearest block for `@block` and `^block` formats and searching for minecarts can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).


# Location parameters

A location parameter, indicated by the `location` parameter type in the documentation above, specifies the location of a block to change or from which to search for a block or minecart. A location parameter can contain spaces and uses the remainder of the parameters, hence why it is always the last parameter of a command.

Location parameters can take the following forms:

* **`X Y Z`**<br>where `X`, `Y`, and `Z` are absolute world coordinates, e.g. `124 64 -855`.
* **`~ΔX ~ΔY ~ΔZ`**<br>where `ΔX`, `ΔY`, and `ΔZ` are relative world coordinates using [tilde notation](https://minecraft.fandom.com/wiki/Coordinates#Commands). Relative world coordinates can mix with absolute coordinates, e.g. `~2 64 ~-1`.
* **`@block`**<br>where `block` is the [ID of a block material](https://minecraftitemids.com/types/material), e.g. `@crimson_hyphae`. The location resolves to the nearest block of this material. The range of searching for the nearest block can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).
* **`^block`**<br>where `block` is the [ID of a block material](https://minecraftitemids.com/types/material), e.g. `^crimson_hyphae`. The location resolves to **one block above** the nearest block of this material, which is useful for controlling rails that are on top of a particular block. The range of searching for the nearest block can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).
* **`~`**<br>which specifies the location of the command sender. This format is logically equivalent to `~ ~ ~`, but is shorter to write. Commands with optional and omitted locations default to `~` as the location to use.

# Query parameters

A query parameter, indicated by the `query` parameter type in the documentation above, specifies the code or codes of minecarts that match and for which a rail shape or block material should change. If a minecart with a matching code is found in the query range, the change is made, otherwise the block keeps its original state. The range of searching for minecarts can be configured in the [plugin configuration](https://github.com/danae/gregorail/wiki/Configuration).

Query parameters can take the following formats:
* **`code`**<br>matches a single code "code" exact, e.g. `IC10`.
* **`prefix*`**<br> matches all codes that start with the string "prefix", e.g. `IC*` to match all intercity codes.
* **`*suffix`**<br> matches all codes that end with the string "suffix", e.g. `*10` to match all codes ending in "10".
* **`*match*`**<br> matches all codes that contain the string "match", e.g. `*RE*` to match all codes containing "RE".
* **`code1|code2`**<br>matches one of the alternatives separated by pipes, e.g. `IC10|IC11`.

All of the query formats can be combined in a query, e.g. `IC10|IC11|RE*`, matches "IC10" or "IC11" exact, or all codes that start with "RE".

# Permissions

All commands have matching permission nodes which are granted by default, except the `/gregorail` command, which only has one overarching permission node and is only granted to server operators. The permission nodes are the following:

* `gregorail.admin`: Allows the use of `/gregorail`.
* `gregorail.cart`: Allows the use of all subcommands of `/gcart`.
  * `gregorail.cart.set`: Allows the use of only `/gcart set`.
  * `gregorail.cart.clear`: Allows the use of only `/gcart clear`.
  * `gregorail.cart.promptset`: Allows the use of only `/gcart promptset`.
  * `gregorail.cart.speed`: Allows the use of only `/gcart speed`.
  * `gregorail.cart.speedif`: Allows the use of only `/gcart speedif`.
* `gregorail.rail`: Allows the use of all subcommands of `/grail`.
  * `gregorail.rail.switch`: Allows the use of only `/grail switch`.
  * `gregorail.rail.switchif`: Allows the use of only `/grail switch`.
  * `gregorail.rail.block`: Allows the use of only `/grail block`.
  * `gregorail.rail.blockif`: Allows the use of only `/grail blockif`.
* `gregorail.locate`: Allows the use of all subcommands of `/glocate`.
  * `gregorail.locate.block`: Allows the use of only `/glocate block`.
  * `gregorail.locate.cart`: Allows the use of only `/glocate cart`.