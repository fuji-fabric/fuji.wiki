# Permission and Meta

## Permission

### Introduction
Fuji uses the mojang vanilla permission system which includes the following permission-level: 0/1/2/3/4/op

Most of the commands provides by fuji requires `no permission` to use.

Some of the commands requires the `permission-level` to be `op` to use.

However, if you really want to define `permission` for each `command`, you can use `CommandPermissionModule`.

**In short, the `CommandPermissionModule` is used to `override` the `required permission of the command`.**

> Please note that, some modules support `meta`, see also: [meta](https://github.com/sakurawald/fuji-fabric/wiki/Meta)

### Example
#### Example 1

The command `/seed` provided by mojang requires `no permission`, **but requires the `permission-level` to be `op`**.

Let's say you **want** to let normal players to use `/seed` command, but you don't want to set `op` for them.
Then you can grant `/lp group default permission set fuji.permission.seed true` (This means `override` the `required permission of the command` to `fuji.permission.seed`) for them.
>  

#### Example 2

The command `/list` provides by mojang requires `no permision`.

Let's say you **don't want** to let normal players to use `/list` command.
But since this command requires `no permission`, so you can't ban it via `luckperms`.
In this case, you can grant `/lp group default permission set fuji.permission.list false` (This means `override` the `required permission of the command` to `fuji.permission.list`) for them.

#### Example 3

You want to undo the overrides.

Just issue `/lp group default permission set fuji.permission.seed unset`.

## Meta

### Description
A `meta` which is used for option purpose is like a `permission`.

You can grant a `meta` for a `player` or `group` in a similar way.

> A `meta` **is not** a `permission`, you can't use the way `/lp group default permission ...` to set a `meta`

### Example

#### Example 1

The `Home` module supports the meta `fuji.home.home_limit`, which controls how many homes a player can create.
Let's say you want to limit the max homes to 3: `/lp group default meta set fuji.home.home_limit`
