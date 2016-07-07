* Everything in the include is prefixed with "WOW_".
* Currently only the callbacks get called server-wide. You can't for example create a boss in your gamemode and use the functions of this include in a filterscript.
* [Defines](./Defines)
* [Functions](./Functions)
* [Callbacks](./Callbacks)
* [Types](./Types)

##Installation
* Put the `WOW.inc` file in the `pawno/include`.
* Put `#include <WOW>` in the filterscript/gamemode you want to use the include in.
* Any [redefinitions](./Defines) should be put before `#include <WOW>`.