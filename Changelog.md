## Changes in V1.0.0 Beta 002

* Implemented monster_generic head turn support (Thanks vasiavasiavasia95)
* Properly check if player should be frozen on restore

### Code cleanup

* Remove void from functions taking no arguments (clang-tidy modernize-redundant-void-arg)
* Use override specifier where needed (clang-tidy modernize-use-override)

## Changes in V1.0.0 Beta 001

All changes from Half-Life Updated up until Beta 4 are included: https://github.com/Solokiller/halflife-updated/wiki/Changelog

* Added tool to convert Blue Shift BSP files to standard Half-Life BSP format
* Fixed game potentially crashing when saving and/or loading the game in ba_outro (halflife issue [[#1014|https://github.com/ValveSoftware/halflife/issues/1014]])