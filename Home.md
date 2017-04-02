* Everything in the include is prefixed with `WOW_`.
* Currently only the callbacks get called server-wide. You can't for example create a boss in your gamemode and execute the functions of this include on it, in a filterscript. Say you have 2 filterscripts loaded that use this include with each 1 boss. Both bosses will react to actions that happen to one of them, because they are both bossid 0. This will be fixed when this project gets rewritten as a plugin. For the time being you will have to create both bosses in the same script to circumvent this problem, or do an additional check on the boss's npcid as well.
* [Defines](./Defines)
* [Functions](./Functions)
* [Callbacks](./Callbacks)
* [Types](./Types)

## Requirements
* The latest working version of [FCNPC](http://forum.sa-mp.com/showthread.php?t=428066).
* A [samp version](https://www.sa-mp.com/download.php) which is compatible with the latest FCNPC version.
* If [WOW_USE_MAP_ANDREAS](./General-defines#wow_use_map_andreas) is defined true, [MapAndreas v1.2.1](http://forum.sa-mp.com/showthread.php?t=275492).

## Installation
* Put the `WOW.inc` [file](../tree/master/include/WOW.inc) in the `pawno/include` folder.
* Put `#include <WOW>` in the filterscript/gamemode you want to use the include in.
* Any [redefinitions](./Defines) should be put [before](../tree/master/example/WOWExample.pwn#L20) `#include <WOW>`.

## Notes
I chose not to use many timers and work with only 1 timer that handles everything. This however has the disadvantage of slight inaccuracy.
* **Method 1:**
  * We use only 1 global timer.
  * Say `WOW_UPDATE_TIME` == 50 ([default](./General-defines#wow_update_time)).
  * Say Spell1 has a casttime of 2120 ms.
  * &#10132; The cast will take 2150 ms instead of 2120 ms.
  * &#10132; If you have 200 bosses, you wil still have only 1 timer.
  * &#10132; A [WOW_CAST_BAR_SHOW_EXTRA_TIME](./General-defines#wow_cast_bar_show_extra_time) or [castTime](./Spell-functions#wow_setspellcasttime) not equal to a multiple of [WOW_UPDATE_TIME](./General-defines#wow_update_time) will effectively act like they are equal to the first greater multiple of WOW_UPDATE_TIME.
* **Method 2:**
  * We use a timer for every boss.
  * `WOW_UPDATE_TIME` is irrelevant.
  * Say Spell1 has a casttime of 2120 ms.
  * &#10132; The cast will take 2120 ms.
  * &#10132; If you have 200 bosses, you wil have 200 timers!
* **Conclusion:**
With the second method we can potentially use a lot of timers. With the first method we use only 1 timer and the difference in ms is not even noticable, so thats why I chose this method.