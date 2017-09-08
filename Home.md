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

I chose not to use many timers and work with only 1 timer that handles everything. This however has the disadvantage of slight inaccuracy.
* **Method 1:**
  * We use only 1 global timer.
  * Say `FAI_UPDATE_TIME` == 50 ([default](./General-defines#fai_update_time)).
  * Say Spell1 has a casttime of 2120 ms.
  * &#10132; The cast will take 2150 ms instead of 2120 ms.
  * &#10132; If you have 200 bosses, you wil still have only 1 timer.
  * &#10132; A [FAI_CAST_BAR_SHOW_EXTRA_TIME](./General-defines#fai_cast_bar_show_extra_time) or [castTime](./Spell-functions#fai_setspellcasttime) not equal to a multiple of [FAI_UPDATE_TIME](./General-defines#fai_update_time) will effectively act like they are equal to the first greater multiple of FAI_UPDATE_TIME.
* **Method 2:**
  * We use a timer for every boss.
  * `FAI_UPDATE_TIME` is irrelevant.
  * Say Spell1 has a casttime of 2120 ms.
  * &#10132; The cast will take 2120 ms.
  * &#10132; If you have 200 bosses, you wil have 200 timers!
* **Conclusion:**
With the second method we can potentially use a lot of timers. With the first method we use only 1 timer and the difference in ms is not even noticable, so thats why I chose this method.