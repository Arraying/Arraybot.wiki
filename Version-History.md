# Past Updates

Here is an archive of Arraybot's versions since v5.0.0. You can also find these updates in the `#updates` channel of the [support server](http://guild.arraybot.xyz/).

Very minor updates are not listed.

## Arraybot 5.6.5
01/11/20
- Compatibility fixes.
***
## Arraybot 5.6.4
31/10/2020
- Compatibility fixes.
***
## Arraybot 5.6.1
14/09/2019
- Added fix to togglerole not working as intended.
***
## Arraybot 5.6.0
14/09/2019
- Migrated to JDA 4 (potential bugfixes, but potential instability).
- Updated other dependencies to the latest versions.
***
## Arraybot 5.5.4
01/09/2018
- Added functionality to see [custom command data](custom#info) (`//custom info <name>`).
- Fixed critical script custom command bug,
- Fixed [announcements](announcements) interval bug
- Fixed [announcements](announcements) Redis bug.
- Updated Prime.
- Updated JDA.
***
## Arraybot 5.5.3
28/07/2018
- Added ability to specify command aliases in [command enabling/disabling](Commands#enable--disable).
- Added announcement channel permission checking.
- Potentially fixed NPE for filter bypasses.
- Potentially fixed error disabling [announcements](announcements).
- Minor improvements to code and code format.
***
## Arraybot 5.5.2
26/07/2018
- Added [argument placeholder](Custom#setvalue) for startswith [custom commands](Custom) ({argument_1}, {argument_2}, etc).
***
## Arraybot 5.5.1
26/07/2018
- Removed debug statements.
- Updated JDA.
***
## Arraybot 5.5.0
22/07/2018
- Added [announcements](announcements). These will send in a channel X every Y minutes. Get started with //announcements.
- Added functionality to get custom variable keys in script custom commands (storage.getKeys())
- Removed the //skin command (broken, too tedious to move).
- Removed the currency conversion from [//convert](convert) (broken, new API is paid).
- Fixed Urban Dictionary API issue with [//urban](urban), this should work again.
- Fixed [//cat](cat), moved to new API.
- Fixed an annoying RestAction failure on startup.
- Changed [//dog](dog), now sends as image rather than link, like [//cat](cat).
- Revamped Redis handling.
- Updated JDA.
***
## Arraybot 5.4.1
21/07/2018
- Reworked script custom commands, minor checks and failsafes.
- Added proper exception handling.
- Fixed a failsafe not doing its job.
- Monitoring a patch for another failed failsafe.
- Updated Prime.
***
## Arraybot 5.4.0
17/07/2018
- Moved to Prime for script management.
- Added support for GitHub gists (value: https://gist.github.com/username/gist/raw).
- Added support for script "imports", act like C++ preprocessors. Usage: #include <url>.
- Added standard library (WIP). Usage: #include libraryName, notice how this is not a URL.
- Added time support inside script custom commands.
- Cleaned up internals, preparing to clean even more code.
- Looking into solving minor issues and expanding functionality.
- [Translations](language) are FINALLY ready. I reckon it will take a few days for all of them to roll out, but I'll be sending out tools to the translators.
- Updated Kotys.
- Updated JDA.
***
## Arraybot 5.3.0
04/07/2018
- Cleaned up entire repository and project in general.
- Fixed mobile issues with [--toid](Custom#setvalue).
- Added functionality to delete a message in script CCs.
- We have updated our privacy policy, active 25th May.
- Updated all dependencies, including JDA.
***
## Arraybot 5.2.0
03/03/2018
- Revamped script custom commands, existing ones WILL be broken. Please DM me if you would like me to fix this.
- Fixed a lot of bugs. The store ran out of bug spray. 
- Updated JDA.
***
## Arraybot 5.1.4
04/02/2018
- Emergency patch
- JDA rollback
- Version 5.2 is coming soon
***
## Arraybot 5.1.3
19/12/2017
- Fixed permissions
- Overhauled [clear](clear) command
- Clear command "--channel" parameter available
- Bug fixes
- Updated JDA
***
## Arraybot 5.1.2
09/12/2017
- Added permission to command info of built in commands.
- Made the permission display the Discord permission rather than enum constant name.
- Enhanced the [lookup](lookup) command.
- Tweaked internals.
***
## Arraybot 5.1.1
07/12/2017
- The internal database handler has beek tweaked.
- A make-do script ratelimiter has been implemented.
- Some Zeus issues have been fixed.
- [Temporary mutes](tempmute) have been fixed.
- [Random custom command](custom#setvalue) options are now back. However, for them to work, you need "--random" in the value. For example: "optionA;optionB--random"
- Many bugs have been fixed, and a lot of duct tape has been applied.
***
## Arraybot 5.0.0
04/12/2017
- Changed everything

***

Check the `#updates` channel of the [support server](http://guild.arraybot.xyz/) for more history.