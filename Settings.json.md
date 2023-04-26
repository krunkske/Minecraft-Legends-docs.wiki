### Location

`{root}\data\resource_packs\badger_base\gamelayer\launcher\settings.json`


***

### Overview

settings.json is read every time the game is loaded and tells the game how to render the settings GUI. It does not store the user's settings configuration. These are stored at `%AppData%/Minecraft Legends/minecraftpe/local/options.txt`


***

### Unused Settings

Some options within the document are disabled (are formatted as comments) and can be re-enabled by removing the comment demarcations All of these can be found below.

Settings that can be re-enabled and work in game are marked with a "**✓**" whereas ones that can't are marked with a "**✗**"
* `ctrl_autojump` - Accessibility **✓**. Allows the user to toggle autojump (check if setting works!!)
* `gfx_tooltips` - Controller **✓**. _Unknown_. Presumably adds some form of tooltips into the game but does nothing noticeable
* `gfx_gamepad_cursor` - Controller **✓**. _Unknown_. Presumably should enable a cursor in GUIs but does nothing noticeable
* `mp_username` - 'Profile' (unused panel) **✗**. _Unknown_. Presumably allows the user to change their username in multiplayer

### Developer Settings

The document also contains hidden debug settings which crash the game when enabled. Comments state that published builds have the GUI disabled entirely, with the majority of settings being unavailable.

Some of the debug settings can be copied over to other settings panels and work. Settings that can be re-enabled and work in game are marked with a "**✓**" whereas ones that can't are marked with a "**✗**"

* `dev_showbuildinfo` - **✗**. _Unknown_. Presumably shows information about the current game build
* `dev_showDevConsoleButton` - **✗**. _Unknown_. Maybe allows the developer console button to be shown in the controls GUI
* `gfx_auto_skip_splash_fmvs` - **✓**. Skips the intro videos that play after the "press to start" GUI
* `dev_allow_cinematics_skip` - **✓**. Allows unskippable cinematics to be skippied

* test more dev settings