[Home](Home) ▸ [Callbacks](Callbacks) ▸ **Boss callbacks**

* During an encounter, [WOW_OnBossEncounterStart](#wow_onbossencounterstart) will be called at the beginning of the encounter and [WOW_OnBossEncounterStop](#wow_onbossencounterstop) will be called at the end of the encounter.
* During an encounter, [WOW_OnPlayerGetAggro](#wow_onplayergetaggro) and [WOW_OnPlayerLoseAggro](#wow_onplayerloseaggro) can be called multiple times for different players.

##### WOW_OnBossEncounterStart
> * **Description:** This callback is called when a player gets aggro from an idle boss.
> * **Parameters:** 
>   * `bossid`: The ID of the boss for which the encounter started.
>   * `bool:reasonShot`: True if the boss was damaged from afar, false if the player entered the boss's aggro range or [WOW_SetBossTarget](./Boss-functions#wow_setbosstarget) was successfully used.
>   * `firstTarget`: The ID of the player that took aggro from the idle boss.
> * **Return values:** This callback does not handle returns.

##### WOW_OnBossEncounterStop
> * **Description:** This callback is called when no valid players are available for the boss after the encounter started.
> * **Parameters:** 
>   * `bossid`: The ID of the boss for which the encounter started.
>   * `bool:reasonDeath`: True if the encounter stopped because the boss died, false if the encounter stopped because the boss was respawned, was destroyed, the target was out of range and [WOW_SetBossAggroRange](./Boss-functions#wow_setbossaggrorange) with `checkForTarget` true was used, the target was an NPC and [WOW_SetBossAllowNPCTargets](./Boss-functions#wow_setbossallownpctargets) with `checkForTarget` true was used, [WOW_SetBossTarget](./Boss-functions#wow_setbosstarget) with INVALID_PLAYER_ID was used.
>   * `lastTarget`: The ID of the last player that had aggro from the boss.
> * **Return values:** This callback does not handle returns.

##### WOW_OnPlayerGetAggro
> * **Description:** This callback is called when a player gets aggro from a boss.
> * **Parameters:** 
>   * `playerid`: The ID of the player that got aggro from the boss.
>   * `bossid`: The ID of the boss that the player aggroed.
> * **Return values:** This callback does not handle returns.

##### WOW_OnPlayerLoseAggro
> * **Description:** This callback is called when a player loses aggro from a boss.
> * **Parameters:** 
>   * `playerid`: The ID of the player that lost aggro from the boss.
>   * `bossid`: The ID of the boss that the player lost aggro from.
> * **Return values:** This callback does not handle returns.