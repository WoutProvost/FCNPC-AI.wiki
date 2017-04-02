[Home](Home) ▸ [Functions](Functions) ▸ **Boss functions**

* A player will [aggro](./Boss-callbacks#wow_onplayergetaggro) an idle boss, if the player damages him from afar, either by using [WOW_DamageBoss](#wow_damageboss) or by [physically afflicting damage](https://github.com/Open-GTO/FCNPC#callbacks) to the boss.
* A player will [aggro](./Boss-callbacks#wow_onplayergetaggro) an idle boss, if he comes within the boss's [aggroRange](#wow_getbossaggrorange).
* If you don't want a player to [aggro](./Boss-callbacks#wow_onplayergetaggro) a boss if they come too close to that boss, set that boss's [aggroRange](#wow_setbossaggrorange) to 0.0.
* A player will [lose](./Boss-callbacks#wow_onplayerloseaggro) aggro from a boss if that player becomes [invalid](#wow_isbossvalidforplayer) for the boss, or if the boss [streames out](https://wiki.sa-mp.com/wiki/OnPlayerStreamOut) for that player.
* A player will [lose](./Boss-callbacks#wow_onplayerloseaggro) aggro if the boss: dies, is respawned, is destroyed, out of aggro range when [WOW_SetBossAggroRange](#wow_setbossaggrorange) with `checkForTarget` true is used, or if the target is an NPC when [WOW_SetBossAllowNPCTargets](#wow_setbossallownpctargets) with `checkForTarget` true is used.
* If the boss's target becomes [invalid](#wow_isbossvalidforplayer), he will try to find a new valid target within his [aggroRange](#wow_getbossaggrorange). If there are multiple players in his aggro range, the closest player will be chosen. If he doesn't find a player, the encounter [stops](./Boss-callbacks#wow_onbossencounterstop).
* The boss's textdraws will show for a player if the boss is [valid](#wow_isbossvalidforplayer) for that player.
* If the player is in the [displayRange](#wow_getbossdisplayrange) of more than 1 boss, only the closest boss will show for that player.
* If you don't want to show a boss's textdraws at all, set that boss's [displayRange](#wow_setbossdisplayrange) to 0.0.

##### WOW_CreateBossFull
> * **Description:** Creates a boss with customized settings.
> * **Parameters:** 
>   * `name[]`: The playername the boss should have. See [SetPlayerName](http://wiki.sa-mp.com/wiki/SetPlayerName) for any restrictions.
>   * `fullName[]`: See [WOW_SetBossFullName](#wow_setbossfullname). Defaults to [WOW_INVALID_STRING](./Critical-defines).
>   * `iconid`: See [WOW_SetBossMapiconInfo](#wow_setbossmapiconinfo). Defaults to [WOW_INVALID_ICON_ID](./Critical-defines).
>   * `iconMarker`: See [WOW_SetBossMapiconInfo](#wow_setbossmapiconinfo). Defaults to 23 which is the [Skull/Loco](https://wiki.sa-mp.com/wiki/MapIcons) markerid.
>   * `iconColor`: See [WOW_SetBossMapiconInfo](#wow_setbossmapiconinfo). Defaults to [0xff0000ff](http://www.colorpicker.com/FF0000).
>   * `iconStyle`: See [WOW_SetBossMapiconInfo](#wow_setbossmapiconinfo). Defaults to [MAPICON_LOCAL](https://wiki.sa-mp.com/wiki/MapIconStyle).
>   * `Float:maxHealth`: See [WOW_SetBossMaxHealth](#wow_setbossmaxhealth) with `keepHealthPercent` false. Defaults to 100000.0.
>   * `Float:rangeDisplay`: See [WOW_SetBossDisplayRange](#wow_setbossdisplayrange). Defaults to 100.0.
>   * `Float:rangeAggro`: See [WOW_SetBossAggroRange](#wow_setbossaggrorange) with `checkForTarget` false. Defaults to 20.0.
>   * `bool:displayIfDead`: See [WOW_SetBossDisplayIfDead](#wow_setbossdisplayifdead). Defaults to true.
>   * `Float:currentHealth`: See [WOW_SetBossCurrentHealth](#wow_setbosscurrenthealth) with `keepHealthPercent` false. Defaults to -1.0.
>   * `targetid`: See [WOW_SetBossTarget](#wow_setbosstarget) with `checkForAggroRange` false. Defaults to INVALID_PLAYER_ID.
>   * `moveType`: See [WOW_SetBossMoveInfo](#wow_setbossmoveinfo). Defaults to [MOVE_TYPE_SPRINT](https://github.com/Open-GTO/FCNPC#definitions).
>   * `Float:moveSpeed`: See [WOW_SetBossMoveInfo](#wow_setbossmoveinfo). Defaults to [MOVE_SPEED_AUTO](https://github.com/Open-GTO/FCNPC#definitions).
>   * `bool:moveUseMapAndreas`: See [WOW_SetBossMoveInfo](#wow_setbossmoveinfo). Defaults to false.
>   * `Float:moveRadius`: See [WOW_SetBossMoveInfo](#wow_setbossmoveinfo). Defaults to 0.0.
>   * `bool:moveSetAngle`: See [WOW_SetBossMoveInfo](#wow_setbossmoveinfo). Defaults to true.
>   * `Float:rangedAttackDistance`: See [WOW_SetBossRangedAttackInfo](#wow_setbossrangedattackinfo). Defaults to 20.0.
>   * `rangedAttackDelay`: See [WOW_SetBossRangedAttackInfo](#wow_setbossrangedattackinfo). Defaults to -1.
>   * `bool:rangedAttackSetAngle`: See [WOW_SetBossRangedAttackInfo](#wow_setbossrangedattackinfo). Defaults to true.
>   * `Float:meleeAttackDistance`: See [WOW_SetBossMeleeAttackInfo](#wow_setbossmeleeattackinfo). Defaults to 1.0.
>   * `meleeAttackDelay`: See [WOW_SetBossMeleeAttackInfo](#wow_setbossmeleeattackinfo). Defaults to -1.
>   * `bool:meleeAttackUseFightStyle`: See [WOW_SetBossMeleeAttackInfo](#wow_setbossmeleeattackinfo). Defaults to false.
>   * `bool:allowNPCTargets`: See [WOW_SetBossAllowNPCTargets](#wow_setbossallownpctargets) with `checkForTarget` false. Defaults to false.
> * **Return values:** 
>   * `Valid bossid`: The function executed successfully.
>   * `WOW_INVALID_BOSS_ID`: The function failed to execute. [WOW_MAX_BOSSES](./Boss-defines#wow_max_bosses) limit was reached before, or [FCNPC_Create](https://github.com/Open-GTO/FCNPC#natives) failed.

##### WOW_CreateBoss
> * **Description:** Creates a boss with all settings as their default values.
> * **Parameters:** 
>   * `name[]`: See [WOW_CreateBossFull](#wow_createbossfull).
> * **Return values:** See [WOW_CreateBossFull](#wow_createbossfull).

##### WOW_GetBossFullName
> * **Description:** Get a boss's fullName.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the fullName of.
>   * `name[]`: An array into which to store the fullName, passed by reference.
>   * `len`: The length of the string that should be stored. Recommended to be [WOW_MAX_BOSS_FULL_NAME](./Boss-defines#wow_max_boss_full_name).
> * **Return values:**  
>   * `FullName length`: The function executed successfully.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossFullName
> * **Description:** Set a boss's fullName which is displayed in TextDraw 3.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the fullName of.
>   * `name[]`: The name to set. Max length is [WOW_MAX_BOSS_FULL_NAME](./Boss-defines#wow_max_boss_full_name). If [WOW_INVALID_STRING](./Critical-defines) is given, this will be set to be the same as the playerName. To give the boss no name, use a [null string](./Critical-defines) which is `""`. 
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_GetBossMapiconInfo
> * **Description:** Get a boss's iconid, iconMarker, iconColor and iconStyle.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the mapiconInfo of.
>   * `&iconid`: The variable into which to store the iconid, passed by reference.
>   * `&iconMarker`: The variable into which to store the iconMarker, passed by reference.
>   * `&iconColor`: The variable into which to store the iconColor, passed by reference.
>   * `&iconStyle`: The variable into which to store the iconStyle, passed by reference.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossMapiconInfo
> * **Description:** Set a boss's iconid, iconMarker, iconColor and iconStyle which will display on the map at the bosses position. See [SetPlayerMapIcon](https://wiki.sa-mp.com/wiki/SetPlayerMapIcon). If [WOW_INVALID_ICON_ID](./Critical-defines) is used, no mapicon will display and the other values will be ignored.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the mapiconInfo of.
>   * `iconid`: The iconid to set. Defaults to [WOW_INVALID_ICON_ID](./Critical-defines).
>   * `iconMarker`: The iconMarker to set. Defaults to 23 which is the [Skull/Loco](https://wiki.sa-mp.com/wiki/MapIcons) markerid.
>   * `iconColor`: The iconColor to set. Defaults to [0xff0000ff](http://www.colorpicker.com/FF0000).
>   * `iconStyle`: The iconStyle to set. Defaults to [MAPICON_LOCAL](https://wiki.sa-mp.com/wiki/MapIconStyle).
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_GetBossMaxHealth
> * **Description:** Get a boss's maxHealth.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the maxHealth of.
>   * `&Float:health`: The variable into which to store the maxHealth, passed by reference.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossMaxHealth
> * **Description:** Set a boss's maxHealth.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the maxHealth of.
>   * `Float:health`: The maxHealth to set. If a value <= 0.0 was given, it will be reset to 0.0 and the boss will die immediately.
>     * `Note`: When using very large values like > = 2 billion, bugs can occur due to [overflow](https://en.wikipedia.org/wiki/Arithmetic_overflow).
>   * `bool:keepHealthPercent `: Should [currentHealth](#wow_setbosscurrenthealth) be adapted? Defaults to false.
>      * `true`: This will update the boss's currentHealth as well so that the boss keeps the same health percentage. For example: maxHealth 500, currentHealth 200, percent is 0.4 &#10132; maxHealth set to 1000, currentHealth will change to 400, percent is still 0.4.
>      * `false`: 
>        1. `Value > = currentHealth`: This will not change the boss's currentHealth. For example: maxHealth 500, currentHealth 200, percent is 0.4 &#10132; maxHealth set to 1000, currentHealth is still 200, percent is now 0.2.
>        2. `Value < currentHealth`: This will as well lower the boss's currentHealth to be equal to the value given, because a boss can't have more currentHealth than maxHealth. For example: maxHealth 500, currentHealth 200, percent is 0.4 &#10132; maxHealth set to 150, currentHealth will change to 150, percent is now 1.0.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_GetBossDisplayRange
> * **Description:** Get a boss's displayRange.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the displayRange of.
>   * `&Float:range`: The variable into which to store the displayRange, passed by reference.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossDisplayRange
> * **Description:** Set the range at which the boss's TextDraws should appear for a player.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the displayRange of.
>   * `Float:range`: The displayRange to set. If a value < 0.0 was given, it will be reset to 0.0. If the value is 0.0 the boss's TextDraws will never show.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_GetBossAggroRange
> * **Description:** Get a boss's aggroRange.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the aggroRange of.
>   * `&Float:range`: The variable into which to store the aggroRange, passed by reference.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossAggroRange
> * **Description:** Set the range at which a player [aggros](./Boss-callbacks#wow_onplayergetaggro) the boss.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the aggroRange of.
>   * `Float:range`: The aggroRange to set. If a value < 0.0 was given, it will be reset to 0.0. If the value is 0.0 no player will [take](./Boss-callbacks#wow_onplayergetaggro) aggro from the boss by approaching him.
>     * `Note`: If aggroRange is 0.0, a target can still be set with [WOW_SetBossTarget](#wow_setbosstarget) or when the boss takes damage from a player. But the encounter will [stop](Boss-callbacks#wow_onbossencounterstart) when his current target becomes invalid.
>   * `bool:checkForTarget `: Should there be checked if the boss's target is still within this new aggroRange? Defaults to false.
>      * `true`: 
>        1. `Target in range`: The target (if there is one) will keep aggro.
>        2. `Target not in range`: The target (if there is one) will [lose](./Boss-callbacks#wow_onplayerloseaggro) aggro.
>      * `false`: The target (if there is one) will keep aggro.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_GetBossDisplayIfDead
> * **Description:** Get a boss's displayIfDead.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the displayIfDead of.
> * **Return values:** 
>   * `1`: The function executed successfully. DisplayIfDead is true.
>   * `0`: The function executed successfully. DisplayIfDead is false.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossDisplayIfDead
> * **Description:** Set wether the boss's TextDraws should keep being shown to players when the boss is dead.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the displayIfDead of.
>   * `bool:displayIfDead`: True to keep displaying the TextDraws, false to do not.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.
> * **Notes:** Setting this option to true has no effect if the boss's [displayRange](#wow_getbossdisplayrange) is 0.

##### WOW_GetBossCurrentHealth
> * **Description:** Get a boss's currentHealth.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the currentHealth of.
>   * `&Float:health`: The variable into which to store the currentHealth, passed by reference.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossCurrentHealth
> * **Description:** Set a boss's currentHealth which is displayed in TextDraw 2 and represented by the TextDraw 0 health bar.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the currentHealth of.
>   * `Float:health`: The currentHealth to set. If a value == 0.0 was given, the boss will die immediately. If a value < 0.0 was given, it will be reset to the boss's [maxHealth](#wow_setbossmaxhealth).
>     * `Note`: When using very large values like > = 2 billion, bugs can occur due to [overflow](https://en.wikipedia.org/wiki/Arithmetic_overflow).
>   * `bool:keepHealthPercent `: Should maxHealth be adapted? Defaults to false.
>      * `true`: This will update the boss's max health as well so that the boss keeps the same health percentage. For example: maxHealth 500, currentHealth 200, percent is 0.4 &#10132; currentHealth is set to 400, maxHealth will change to 1000, percent is still 0.4.
>      * `false`: 
>        1. `Value <= maxHealth`: This will not change the boss's max health. For example: maxHealth 1500, currentHealth 600, percent is 0.4 &#10132; currentHealth set to 1000, maxHealth is still 1500, percent is now 0.66.
>        2. `Value >  maxHealth`: This will as well lower the boss's max health to be equal to the value given, because a boss can't have more currentHealth than maxHealth. For example: maxHealth 500, currentHealth 200, percent is 0.4 &#10132; currentHealth set to 600, maxHealth will change to 600, percent is now 1.0.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_GetBossTarget
> * **Description:** Get a boss's target.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the target of.
> * **Return values:** 
>   * `Valid playerid`: The function executed successfully. The boss has a target.
>   * `INVALID_PLAYER_ID`: The function executed successfully. The boss has no target.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossTarget
> * **Description:** Set boss's target which he will move to and attack.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the target of.
>   * `playerid`: The target to set. Can be INVALID_PLAYER_ID.
>   * `bool:checkForAggroRange`: Should there be checked if this new target is within the aggroRange? Defaults to false.
>      * `true`: 
>        1. `Target in range`: The old target (if there is one) will [lose](./Boss-callbacks#wow_onplayerloseaggro) aggro. The target will be set to the new target and the new target will [get](./Boss-callbacks#wow_onplayergetaggro) aggro. If there was no target before, the encounter will [start](Boss-callbacks#wow_onbossencounterstart). If the new target is INVALID_PLAYER_ID, the encounter will [stop](Boss-callbacks#wow_onbossencounterstop).
>        2. `Target not in range`: The target will not be set and the old target (if there is one) will keep aggro.
>      * `false`: See `Target in range`.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given, or old target was equal to the new target, or the player was not in aggro range when `checkForAggroRange` was true, or the player was invalid for the boss, or the player was not streamed in for the boss.

##### WOW_GetBossMoveInfo
> * **Description:** Get a boss's moveType, moveSpeed, moveUseMapAndreas, moveRadius and moveSetAngle.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the moveInfo of.
>   * `&type`: The variable into which to store the moveType, passed by reference.
>   * `&Float:speed`: The variable into which to store the moveSpeed, passed by reference.
>   * `&bool:useMapAndreas`: The variable into which to store the moveUseMapAndreas, passed by reference.
>   * `&Float:radius`: The variable into which to store the moveRadius, passed by reference.
>   * `&bool:setAngle`: The variable into which to store the moveSetAngle, passed by reference.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossMoveInfo
> * **Description:** Set a boss's moveType, moveSpeed, moveUseMapAndreas, moveRadius and moveSetAngle which will determine his movement settings. See [FCNPC_GoToPlayer](https://github.com/Open-GTO/FCNPC#natives).
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the moveInfo of.
>   * `type`: The moveType to set. Defaults to [MOVE_TYPE_SPRINT](https://github.com/Open-GTO/FCNPC#definitions).
>   * `Float:speed`: The moveSpeed to set. Defaults to [MOVE_SPEED_AUTO](https://github.com/Open-GTO/FCNPC#definitions).
>   * `bool:useMapAndreas`: The moveUseMapAndreas to set. Defaults to false.
>   * `Float:radius`: The moveRadius to set. Defaults to 0.0.
>   * `bool:setAngle`: The moveSetAngle to set. Defaults to true.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.
> * **Notes:** If `useMapAndreas` is true, [WOW_USE_MAP_ANDREAS](./General-defines#wow_use_map_andreas) must not be false to take effect.

##### WOW_GetBossRangedAttackInfo
> * **Description:** Get a boss's rangedAttackDistance, rangedAttackDelay and rangedAttackSetAngle.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the rangedAttackInfo of.
>   * `&Float:distance`: The variable into which to store the rangedAttackDistance, passed by reference.
>   * `&delay`: The variable into which to store the rangedAttackDelay, passed by reference.
>   * `&bool:setAngle`: The variable into which to store the rangedAttackSetAngle, passed by reference.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossRangedAttackInfo
> * **Description:** Set a boss's rangedAttackDistance, rangedAttackDelay and rangedAttackSetAngle which will determine his ranged attack settings. See [FCNPC_AimAtPlayer](https://github.com/Open-GTO/FCNPC#natives).
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the rangedAttackInfo of.
>   * `Float:distance`: The rangedAttackDistance to set. Defaults to 20.0.
>   * `delay`: The rangedAttackDelay to set. Defaults to -1.
>   * `bool:setAngle`: The rangedAttackSetAngle to set. Defaults to true.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_GetBossMeleeAttackInfo
> * **Description:** Get a boss's meleeAttackDistance, meleeAttackDelay and useFightStyle.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the meleeAttackInfo of.
>   * `&Float:distance`: The variable into which to store the meleeAttackDistance, passed by reference.
>   * `&delay`: The variable into which to store the meleeAttackDelay, passed by reference.
>   * `&bool:useFightStyle`: The variable into which to store the useFightStyle, passed by reference.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossMeleeAttackInfo
> * **Description:** Set a boss's meleeAttackDistance, meleeAttackDelay and useFightStyle which will determine his melee attack settings. See [FCNPC_MeleeAttack](https://github.com/Open-GTO/FCNPC#natives).
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the meleeAttackInfo of.
>   * `Float:distance`: The meleeAttackDistance to set. Defaults to 1.0.
>   * `delay`: The meleeAttackDelay to set. Defaults to -1.
>   * `bool:useFightStyle `: The useFightStyle to set. Defaults to false.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.
> * **Notes:** If the boss should attack with the equipped melee weapon instead of with his fists, set `useFightStyle` to false. If the boss should attack with his fists, regardless if he has a melee weapon equipped, set `useFightStyle` to true.

##### WOW_GetBossAllowNPCTargets
> * **Description:** Get a boss's allowNPCTargets.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the allowNPCTargets of.
> * **Return values:** 
>   * `1`: The function executed successfully. AllowNPCTargets is true.
>   * `0`: The function executed successfully. AllowNPCTargets is false.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### WOW_SetBossAllowNPCTargets
> * **Description:** Set wether the boss can target NPC's.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to set the allowNPCTargets of.
>   * `bool:allowNPCTargets`: True to allow NPC targets, false to do not.
>   * `bool:checkForTarget`: Should there be checked if the boss's target is an NPC? Defaults to false.
>      * `true`: 
>        1. `Target is not an NPC`: The target (if there is one) will keep aggro.
>        2. `Target is an NPC`: The target (if there is one) will [lose](./Boss-callbacks#wow_onplayerloseaggro) aggro.
>      * `false`: The target (if there is one) will keep aggro.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_DestroyBoss
> * **Description:** Destroys a boss that was created using one of the [WOW_CreateBoss](#wow_createbossfull) functions.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to destroy.
> * **Return values:**  
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### WOW_DestroyAllBosses
> * **Description:** Destroys all bosses that were created using one of the [WOW_CreateBoss](#wow_createbossfull) functions. This function gets executed automatically when [OnFilterScriptExit](https://wiki.sa-mp.com/wiki/OnFilterScriptExit) is called, if the include is included in a filterscript, or when [OnGameModeExit](https://wiki.sa-mp.com/wiki/OnGameModeExit) is called, if the include is included in a gamemode.
> * **Parameters:** This function has no parameters.
> * **Return values:** This function always returns 1.

##### WOW_IsValidBoss
> * **Description:** Checks if a boss is created.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to check.
> * **Return values: (bool)**  
>   * `true`: The boss is created.
>   * `false`: The boss is not created, or a bossid < 0 was given, or a bossid > = [WOW_MAX_BOSSES](./Boss-defines#wow_max_bosses) was given.

##### WOW_IsBossValidForPlayer
> * **Description:** Checks if a player is valid for a boss.
> * **Parameters:** 
>   * `playerid`: The ID of the player to check if he is valid for the boss.
>   * `bossid`: The ID of the boss to check the player for.
> * **Return values: (bool)**  
>   * `true`: The player is connected, the boss is valid, the player is not equal to the boss's npcid, (the boss is not dead or the boss's displayIfDead is true), (the player is no npc and his interior equals the boss's interior and his world equals the boss's world and his state is not equal to PLAYER_STATE_NONE and his state is not equal to PLAYER_STATE_WASTED and his state is not equal to PLAYER_STATE_SPAWNED and his state is not equal to PLAYER_STATE_SPECTATING and he hasn't got his game paused) or (the player is an npc created with FCNPC and he is valid and he is spawned and he is not dead and his interior equals the boss's interior and his world equals the boss's world).
>   * `false`: The player is not valid for the boss.

##### WOW_IsPlayerInDisplayRange
> * **Description:** Checks if a player is in the [displayRange](#wow_getbossdisplayrange) of a boss.
> * **Parameters:** 
>   * `playerid`: The ID of the player to check.
>   * `bossid`: The ID of the boss to check.
> * **Return values: (bool)**  
>   * `true`: The player is in the displayRange.
>   * `false`: The player is not in the displayRange, or the player is not connected or the boss is not valid.

##### WOW_IsPlayerInAggroRange
> * **Description:** Checks if a player is in the [aggroRange](#wow_getbossaggrorange) of a boss.
> * **Parameters:** 
>   * `playerid`: The ID of the player to check.
>   * `bossid`: The ID of the boss to check.
> * **Return values: (bool)**  
>   * `true`: The player is in the aggroRange .
>   * `false`: The player is not in the aggroRange , or the player is not connected or the boss is not valid.

##### WOW_BossHasMeleeWeapons
> * **Description:** Checks if a boss currently has a [melee weapon](https://wiki.sa-mp.com/wiki/Weapons) equipped.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to check.
> * **Return values: (bool)**  
>   * `true`: The boss has a melee weapon equipped.
>   * `false`: The boss has no melee weapon equipped. Or an invalid bossid was given.

##### WOW_GetBossNPCID
> * **Description:** Get a boss's npcid/playerid.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the npcid of.
> * **Return values:**  
>   * `Valid playerid`: The function executed successfully.
>   * `INVALID_PLAYER_ID`: The function failed to execute. An invalid bossid was given.

##### WOW_GetBossPlayerID
> * **Description:** See [WOW_GetBossNPCID](#wow_getbossnpcid).
> * **Parameters:** See [WOW_GetBossNPCID](#wow_getbossnpcid).
> * **Return values:** See [WOW_GetBossNPCID](#wow_getbossnpcid).

##### WOW_GetBossTextDraw
> * **Description:** Get one of a boss's TextDraw IDs.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the TextDraw of.
>   * `textdraw`: The TextDraw of the boss.
> * **Return values: (Text)**  
>   * `Text:Valid TextDraw`: The function executed successfully.
>   * `Text:INVALID_TEXT_DRAW`: The function failed to execute. An invalid bossid was given, or a textdraw < 0 was given, or a textdraw > = [WOW_MAX_BOSS_TEXTDRAWS](./Critical-defines) was given.

##### WOW_GetBossCurrentHealthPercent
> * **Description:** Get a boss's currentHealthPercent which is displayed in TextDraw 1. This will be different from just using `currentHealth / maxHealth * 100`, because `floatround_ceil` is used for various reasons.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to get the currentHealthPercent of.
> * **Return values:**  
>   * `Valid percent`: The function executed successfully.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### WOW_GetBossIDFromNPCID
> * **Description:** Get an npc's bossid.
> * **Parameters:** 
>   * `playerid`: The ID of the npc to get the bossid of.
> * **Return values:**  
>   * `Valid bossid`: NPC is a boss.
>   * `WOW_INVALID_BOSS_ID`: NPC is not a boss.

##### WOW_GetBossIDFromPlayerID
> * **Description:** See [WOW_GetBossIDFromNPCID](#wow_getbossidfromnpcid).
> * **Parameters:** See [WOW_GetBossIDFromNPCID](#wow_getbossidfromnpcid).
> * **Return values:** See [WOW_GetBossIDFromNPCID](#wow_getbossidfromnpcid).

##### WOW_DamageBoss
> * **Description:** Damage a boss.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to damage.
>   * `damagerid`: The ID of the player that gets credit for the damage. Can be INVALID_PLAYER_ID.
>   * `Float:amount`: The amount of damage to be afflicted.
> * **Return values:**  
>   * `1`: The boss died because of the damage.
>   * `0`: The boss didn't die, or the boss is not valid, or the damagerid is not connected, or the boss is already dead, or the players's interior doesn't equal the boss's interior.
* **Notes:** Internally, there will be checked if the boss's interior is equal to the players's interior, because the NPC is visible and thus damagable in other interiors.

##### WOW_HealBoss
> * **Description:** Heal a boss.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to heal.
>   * `healerid`: The ID of the player that gets credit for the healing. Can be INVALID_PLAYER_ID.
>   * `Float:amount`: The amount of healing to be afflicted.
> * **Return values:**  
>   * `1`: The boss healed fully because of the healing.
>   * `0`: The boss didn't heal fully, or the boss is not valid, or the healrid is not connected, or the boss is dead.

##### WOW_IsEncounterStarted
> * **Description:** Checks if a boss encounter is [started](./Boss-callbacks#wow_onbossencounterstart).
> * **Parameters:** 
>   * `bossid`: The ID of the boss to check the encounter state of.
> * **Return values: (bool)**  
>   * `true`: The boss's encounter has started.
>   * `false`: The boss's encounter has not been started. Or an invalid bossid was given.

##### WOW_StopEncounter
> * **Description:** Stop an encounter of a boss.
> * **Parameters:** 
>   * `bossid`: The ID of the boss to stop the encounter of.
> * **Return values:**  
>   * `1`: The function executed successfully, regardless if the boss's encounter was started or not.
>   * `0`: An invalid bossid was given.