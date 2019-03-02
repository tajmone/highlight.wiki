    Highlight v3.49

# Highlight Themes

An introduction to Highlight color themes.


-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduction](#introduction)
    - [Default vs Base16 Themes](#default-vs-base16-themes)
    - [Themes Categories](#themes-categories)
- [Themes Help](#themes-help)

<!-- /MarkdownTOC -->

-----

# Introduction

Color themes are just Lua files with the `.theme` file extension.

## Default vs Base16 Themes

Highlight ships with more than 190 themes, grouped in two subfolders:

- [`themes/`][themes] — The default themes.
- [`themes/base16/`][themes-base16] — The Base16 themes (enable with `--base16` option).

This subdivision was done to make themes usage more practical, and both Highlight GUI and command line tool allow to chose between the two sets.

## Themes Categories

Since Highlight v3.49, each theme can be associated with one or more categories, providing quick way to filter themes by kewywords when querying Highlight for the list of available themes. For example, to list all the available dark themes:

```
D:\>highlight --list-scripts=themes --list-cat=dark

Installed language definitions matching "dark" (located in C:\Program Files\Highlight\themes\):

aiseered                      : vim aiseered
andes                         : Andes
anotherdark                   : vim anotherdark
base16\3024                   : Base16 3024
base16\apathy                 : Base16 Apathy
base16\ashes                  : Base16 Ashes
base16\atelier-cave           : Base16 Atelier Cave
...
```

Currently, the following category keywords are being used with themes: `dark`/`light`, `vim`, `base16`.

# Themes Help

You can always query Highlight via the command line option `--help=theme` to get summary help information: 

```
THEME HELP:

A colour theme defines the formatting of recognized syntax elements.

These descriptions are saved as Lua scripts in HL_DATA_DIR/themes.

Apply custom themes with --config-file.

Use plug-in scripts (--plug-in) to modify the formatting output.

Print all installed themes with --list-scripts=themes.

Use --base16 to read a theme of the Base16 set.

Exemplary config files:
darkspectrum.theme: dark canvas (vim) 
edit-eclipse:       light canvas (IDE)
bespin.lang:        dark canvas  (Base16)

Refer to README files for configuration syntax and examples.
```

See the [CLI-Help page](./CLI-Help#themes-help) for an always up to date output of the `--help=theme` option. 

<!-----------------------------------------------------------------------------
                               REFERENCE LINKS                                
------------------------------------------------------------------------------>

<!--------------------------- Highlight Folders ------------------------------>

[themes]: https://gitlab.com/saalen/highlight/tree/master/themes "View folder in upstream repository"
[themes-base16]: https://gitlab.com/saalen/highlight/tree/master/themes/base16 "View folder in upstream repository"



<!-- EOF -->