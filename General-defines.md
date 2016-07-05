If a define should be changed from its default value, [redefine](https://wiki.sa-mp.com/wiki/Keywords:Directives#.23define) it before `#include <WOW>`.

#####WOW_USE_MAP_ANDREAS
>* **Description:** Use MapAndreas for npc z-position while moving.
>* **Possible values:** 
>  * `true`: Use MapAndreas. Make sure you have the [plugin](http://forum.sa-mp.com/showthread.php?t=275492) installed. `#include <MapAndreas>` is done automatically in the script.
>  * `false`: Don't use MapAndreas.
>* **Default:** true

#####WOW_UPDATE_TIME
>* **Description:** The amount in ms everything gets updated (show or hide textdraws, show or hide mapicon, increase boss cast progress, increase boss show castbar extra progress, set or unset boss target, boss attack or stop attacking target, boss move or stop moving to target).
>* **Possible values:** See [SetTimer](https://wiki.sa-mp.com/wiki/SetTimer) interval.
>* **Default:** 50

#####WOW_CAST_BAR_SHOW_EXTRA_TIME
>* **Description:** The amount in ms to continue to show the castbar after the cast has finished. If a new spell is cast while the castbar is shown extra, the castbar will be reset and will show the new values.
>* **Possible values:** 
>  * `any positive`: Show castbar extra.
>  * `any negative integer or 0`: Don't show castbar extra.
>* **Default:** 1000

#####WOW_DECIMAL_MARK[link to decimal_mark]
>* **Description:** The decimal mark that should be used in floats. If `'.'` is used this also sets the [number separator](https://en.wikipedia.org/wiki/Decimal_mark#Digit_grouping) to `','`. If any other value is used, the number separator will be `'.'`.
>* **Possible values:** Any character, within ''.
>* **Default:** '.'

#####WOW_SHORTEN_HEALTH
>* **Description:** Shorten the displayed boss health to K when above 999 and to M when above 999999. Both will be a displayed as a float with 2 decimals. So if the [decimal mark][link to decimal_mark] is `'.'`, 1525 will be displayed as 15.25K. When below 1000 the health will always be displayed as an integer.
>* **Possible values:** 
>  * `true`: Use shortened boss health.
>  * `false`: Don't use shortened boss health.
>* **Default:** false