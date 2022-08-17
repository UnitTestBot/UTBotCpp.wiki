
# Status bar icons

Before you start working with UTBot, it is worth to pay attention to the status bar in IDE
and UTBot-specific controls there:

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/statusbar/status-bar-icons.png?raw=true" alt="drawing" height="25"/>

## Connection status

Connection status indicates whether the client and the server have established a connection. 
If the connection is lost, you'll see 

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/statusbar/not-connected.png?raw=true" alt="drawing" height="25"/>

In such case you need to check if UTBot is still running or/and your connection 
settings. For specifying connection settings we recommend using `UTBot Quickstart Wizard`.

Clicking on the connection status icon, you see the list of useful actions that can be invoked:

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/statusbar/status-bar-actions.png?raw=true" alt="drawing" height="100"/>

- `Quickstart Wizard` shows wizard for configuring plugin 
- `Configure project` sends request to UTBot to check that project is configured for 
generating tests. UTBot will check that build directory for UTBot artifacts exists and 
that it contains `compile_commands.json` and `link_commands.json` (for purpose of these 
files see [Compile Database](https://github.com/UnitTestBot/UTBotCpp/wiki/compile-database)). 
In case build directory does not exist or mentioned json files are not present, plugin will 
show notifications with actions to create build directory/json files
- `Reset cache and configure project` maybe useful if UTBot doesn't generate tests. 

## Verbose mode

You can change the verbose option from status bar. 

If verbose mode is enabled or disabled, it is represented as follows:

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/statusbar/verbose-on.png?raw=true" alt="drawing" height="23"/> 

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/statusbar/verbose-off.png?raw=true" alt="drawing" height="23"/> 

