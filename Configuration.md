# Configuration

## Introduction

This page explains files in `config/fuji/`.

> [!TIP]
> All the config files are generated in `config/fuji/` to avoid mess.

## Explanation
### The Runtime-Control Configuration File

The runtime-control configuration file is `config.json`, which controls whether to enable/disable a `module`

See: [the runtime-control configuration file](https://github.com/sakurawald/fuji-fabric/wiki/%5Bconfig.json%5D-%5Ben_us%5D)

### Single-Module Configuration File
The single-module configuration is for a `module`. Some module will generate its own module configuration.

> [!TIP]
> You can un-fold the `Pages` sidebar on the right of your browser to see all available configuration documentation.

## FAQ
### What is the format of config files?
To make the config files more `readable` and `transparent`, we use `.json` as the config file format.

> We try our best to avoid the usage of `.dat` format
(The vanilla minecraft data file format which needs an NBTExplorer to view and edit).

### Where are the config files?
All the config files are inside `config/fuji/` directory, so
that you don't need to figure out some annoy things like where the damning configuration files are.

### How to update to a new version?

> [!TIP]
> It's a good habit to always `backup` and `test` before you put new things into the `production environment`. Here we will illustrate how to upgrade your mod versions in a standard way.
> 
> Although at most case, you can just put the new version of fuji into the `/mods` folder in your production-environment, but that's not a good habit. Don't do that, not only for fuji, but for all other mods.

#### Backup the data
You should back up the folder `config/fuji`.

#### Test the new version in your test-environment
It's highly recommended to build a test-environment for network-maintainer, so that you can test and tweak all the configurations into what you want, without un-expected happens.

You put the `new version` of `fuji` into the `mods/` folder, start the server. Fuji will generate the new configuration structure if there is something new.

After that, you can modify the files in `config/fuji` and test it until the environment meets your need.

#### Apply the changes to your production-environment
Now, you can apply your changes into you production-environment.