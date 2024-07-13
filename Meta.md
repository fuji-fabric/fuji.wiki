# Meta

## Description
A `meta` which is used for option purpose is like a `permission`.

You can grant a `meta` for a `player` or `group` in a similar way.

> A `meta` **is not** a `permission`, you can't use the way `/lp group default permission ...` to set a `meta`

## Example

### Example1

The `Home` module supports the meta `fuji.home.home_limit`, which controls how many homes a player can create.
Let's say you want to limit the max homes to 3: `/lp group default meta set fuji.home.home_limit`