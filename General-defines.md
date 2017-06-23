[Home](Home) ▸ [Defines](Defines) ▸ **General defines**

##### FAI_USE_MAP_ANDREAS
> * **Description:** Use MapAndreas for npc z-position while moving.
> * **Possible values:**
>   * `true`: Use MapAndreas. Make sure you have the [plugin](http://forum.sa-mp.com/showthread.php?t=275492) installed. `#include <MapAndreas>` is done automatically in the script.
>   * `false`: Don't use MapAndreas.
> * **Default:** false
> * **Notes:** This is a global value to include the MapAndreas plugin. It does not define the use of MapAndreas on an individual boss level. If any Boss should use MapAndreas, set this to true and set the boss's `moveUseMapAndreas` setting to true with [FAI_SetBossMoveInfo](./Boss-functions#fai_setbossmoveinfo).

##### FAI_MAP_ANDREAS_MODE
> * **Description:** The MapAndreas mode to use if [FAI_USE_MAP_ANDREAS](#fai_use_map_andreas) is true.
> * **Possible values:** See the [MapAndreas thread](http://forum.sa-mp.com/showthread.php?t=275492).
> * **Default:** MAP_ANDREAS_MODE_FULL
> * **Notes:** If MapAndreas was already initialized in another script, this include will not initialize it again, regardless if the value of FAI_MAP_ANDREAS_MODE is different from the already present mode.

##### FAI_UPDATE_TIME
> * **Description:** The amount in ms everything gets updated (show or hide textdraws, show or hide mapicon, increase boss cast progress, increase boss show castbar extra progress, set or unset boss target, boss attack or stop attacking target, boss move or stop moving to target).
> * **Possible values:** Any valid [SetTimer](https://wiki.sa-mp.com/wiki/SetTimer) interval.
> * **Default:** 50

##### FAI_CAST_BAR_SHOW_EXTRA_TIME
> * **Description:** The amount in ms to continue to show the castbar after the cast has finished. If a new spell is cast while the castbar is shown extra, the castbar will be reset and will show the new values. The cast bar is not shown extra for instant spells.
> * **Possible values:**
>   * `any positive integer`: Show castbar extra.
>   * `any negative integer or 0`: Don't show castbar extra.
> * **Default:** 1000

##### FAI_DECIMAL_MARK
> * **Description:** The [decimal mark](https://en.wikipedia.org/wiki/Decimal_mark) that should be used in floats. If the decimal mark is `'.'`, the [thousands separator](https://en.wikipedia.org/wiki/Decimal_mark#Digit_grouping) will be `','`. If the decimal mark is any other character, the thousands separator will be `'.'`.
> * **Possible values:** Any character, within `''`.
> * **Default:** `'.'`
> * **Notes:**
>   * Only the 2 most common systems are supported.
>   * Unsupported: Custom thousands separator.
>   * Unsupported: Digit grouping behind the decimal mark.
>   * Unsupported: Number systems with other than 3 grouped digits.
>   * Unsupported: Number systems with irregular digit grouping.

##### FAI_SHORTEN_NUMBERS
> * **Description:** Shorten the displayed boss health and mana to K when above 999, to M when above 999999 and to B when above 999999999. The numbers will be displayed as a float with 2 decimals. So if the [decimal mark](#fai_decimal_mark) is `'.'`, 1525 will be displayed as 15.25K. When below 1000 the numbers will always be displayed as an integer.
> * **Possible values:**
>   * `true`: Use shortened boss health and mana.
>   * `false`: Don't use shortened boss health and mana.
> * **Default:** false