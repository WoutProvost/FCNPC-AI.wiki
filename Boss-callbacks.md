[Home](Home) ▸ [Callbacks](Callbacks) ▸ **Boss callbacks**

##### <a name="fai_onbossencounterstart">FAI_OnBossEncounterStart`(bossid, bool:reasonShot, firstTarget)`</a>
> * **Description:** This callback is called when a player gets aggro from an idle boss.
> * **Parameters:**
>   * `bossid`: The ID of the boss for which the encounter started.
>   * `bool:reasonShot`: True if the boss was damaged from afar, false if the player entered the boss's aggro range or [FAI_SetBossTarget](./Boss-functions#fai_setbosstarget) was successfully used.
>   * `firstTarget`: The ID of the player that took aggro from the idle boss.
> * **Return values:** This callback does not handle returns.
> * **Notes:** Called once during the whole encounter, which is at the start of the encounter.

##### <a name="fai_onbossencounterstop">FAI_OnBossEncounterStop`(bossid, bool:reasonDeath, lastTarget)`</a>
> * **Description:** This callback is called when no valid players are available for the boss after the encounter started.
> * **Parameters:**
>   * `bossid`: The ID of the boss for which the encounter started.
>   * `bool:reasonDeath`: True if the encounter stopped because the boss died, false if the encounter stopped because the boss was respawned, was destroyed, the target was out of range and [FAI_SetBossAggroRange](./Boss-functions#fai_setbossaggrorange) with `checkForTarget` true was used, the target was an NPC and [FAI_SetBossAllowNPCTargets](./Boss-functions#fai_setbossallownpctargets) with `checkForTarget` true was used, [FAI_SetBossTarget](./Boss-functions#fai_setbosstarget) with INVALID_PLAYER_ID was used.
>   * `lastTarget`: The ID of the last player that had aggro from the boss.
> * **Return values:** This callback does not handle returns.
> * **Notes:** Called once during the whole encounter, which is at the end of the encounter.

##### <a name="fai_onplayergetaggro">FAI_OnPlayerGetAggro`(playerid, bossid)`</a>
> * **Description:** This callback is called when a player gets aggro from a boss.
> * **Parameters:**
>   * `playerid`: The ID of the player that got aggro from the boss.
>   * `bossid`: The ID of the boss that the player aggroed.
> * **Return values:** This callback does not handle returns.
> * **Notes:** Can be called multiple times for different players during the whole encounter.

##### <a name="fai_onplayerloseaggro">FAI_OnPlayerLoseAggro`(playerid, bossid)`</a>
> * **Description:** This callback is called when a player loses aggro from a boss.
> * **Parameters:**
>   * `playerid`: The ID of the player that lost aggro from the boss.
>   * `bossid`: The ID of the boss that the player lost aggro from.
> * **Return values:** This callback does not handle returns.
> * **Notes:**
>   * Can be called multiple times for different players during the whole encounter.
>   *  A player will lose aggro from a boss if that player becomes [invalid](./Boss-functions#fai_isbossvalidforplayer) for the boss, or if the boss [streames out](https://wiki.sa-mp.com/wiki/OnPlayerStreamOut) for that player.
>   * A player will lose aggro if the boss: dies, is respawned, is destroyed, out of aggro range when [FAI_SetBossAggroRange](./Boss-functions#fai_setbossaggrorange) with `checkForTarget` true is used, or if the target is an NPC when [FAI_SetBossAllowNPCTargets](./Boss-functions#fai_setbossallownpctargets) with `checkForTarget` true is used, or if [FAI_SetBossBehaviour](./Boss-functions#fai_setbossbehaviour) with `checkForTarget` true is used.