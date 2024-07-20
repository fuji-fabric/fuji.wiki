# Configuration

## Introduction

This page explains files in `config/fuji/`.

> ![TIP]
> All the config files are generated in `config/fuji/` to avoid mass.

## Explanation
### The Runtime-Control Configuration File

The runtime-control configuration file is `config.json`, which controls whether to enable/disable a `module`

See: [the runtime-control configuration file](https://github.com/sakurawald/fuji-fabric/wiki/docs-gen-%5Bconfig.json%5D)

### Single-Module Configuration File
The single-module configuration is for a `module`. Some module will generate its own module configuration.

> [!TIP]
> You can un-fold the `Pages` sidebar on the right of your browser to see all available configuration documentation.
> The configuration documentation page name starts with `docs gen`

## FAQ
### What is the format of config files?
To make the config files more `readable` and `transparent`, we use `.json` as the config file format.
We try our best to avoid the usage of `.dat` format
(The vanilla minecraft data file format which needs an NBTExplorer to view and edit).

### Where are the config files?
All the config files are inside `config/fuji/` directory so
that you don't need to find out where the config files are.

### How to update to a newer version?
Normally, the newer version will generate missing configuration keys automatically, but if this doesn't work, you can delete the old config file and restart the server to let the newer version generate the default config file.
