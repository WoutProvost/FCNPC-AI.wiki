Everything in the include is prefixed with `FAI_`.<br/>
Questions can be asked in the [forum thread](http://forum.sa-mp.com/showthread.php?p=3733074).
* [Defines](./Defines)
* [Functions](./Functions)
* [Callbacks](./Callbacks)

## Requirements
* A [samp version](https://www.sa-mp.com/download.php) which is compatible with the latest FCNPC version.
* The latest working version of [FCNPC](http://forum.sa-mp.com/showthread.php?t=428066).
* Optionally, [MapAndreas v1.2.1](http://forum.sa-mp.com/showthread.php?t=275492) if [FAI_USE_MAP_ANDREAS](./General-defines#fai_use_map_andreas) is defined true.

## Download
The latest version can be found on the [releases page](../releases).

## Installation
* Put the `FAI.inc` file in the `pawno/include` folder.
* Put `#include <FAI>` in the filterscript/gamemode you want to use the include in.
* Any [redefinitions](./Defines) should be put before `#include <FAI>`.

## Notes
All setters update the functionality without the need of recreating the boss/spell or waiting for the update timer to tick. The change gets executed immediately and any functionality that uses the feature gets updated automatically. The update time is the default value of [FCNPC_SetUpdateRate](https://github.com/ziggi/FCNPC/wiki/Natives#fcnpc_setupdateraterate). It does the following things: show or hide textdraws, show or hide mapicon, increase boss cast progress, increase boss show castbar extra progress, set or unset boss target, boss attack or stop attacking target, boss move or stop moving to target.