[Home](Home) ▸ [Functions](Functions) ▸ **Boss functions**

* A player will [aggro](./Boss-callbacks#fai_onplayergetaggro) an idle boss, if the player damages him from afar, either by using [FAI_DamageBoss](#fai_damageboss) or by [physically afflicting damage](https://github.com/Open-GTO/FCNPC#callbacks) to the boss.
* A player will [aggro](./Boss-callbacks#fai_onplayergetaggro) an idle boss, if he comes within the boss's [aggroRange](#fai_getbossaggrorange).
* If you don't want a player to [aggro](./Boss-callbacks#fai_onplayergetaggro) a boss if they come too close to that boss, set that boss's [aggroRange](#fai_setbossaggrorange) to 0.0.
* A player will [lose](./Boss-callbacks#fai_onplayerloseaggro) aggro from a boss if that player becomes [invalid](#fai_isbossvalidforplayer) for the boss, or if the boss [streames out](https://wiki.sa-mp.com/wiki/OnPlayerStreamOut) for that player.
* A player will [lose](./Boss-callbacks#fai_onplayerloseaggro) aggro if the boss: dies, is respawned, is destroyed, out of aggro range when [FAI_SetBossAggroRange](#fai_setbossaggrorange) with `checkForTarget` true is used, or if the target is an NPC when [FAI_SetBossAllowNPCTargets](#fai_setbossallownpctargets) with `checkForTarget` true is used.
* If the boss's target becomes [invalid](#fai_isbossvalidforplayer), he will try to find a new valid target within his [aggroRange](#fai_getbossaggrorange). If there are multiple players in his aggro range, the closest player will be chosen. If he doesn't find a player, the encounter [stops](./Boss-callbacks#fai_onbossencounterstop).
* The boss's textdraws will show for a player if the boss is [valid](#fai_isbossvalidforplayer) for that player.
* If the player is in the [displayRange](#fai_getbossdisplayrange) of more than 1 boss, only the closest boss will show for that player.
* If you don't want to show a boss's textdraws at all, set that boss's [displayRange](#fai_setbossdisplayrange) to 0.0.

##### FAI_CreateBoss
> * **Description:** Creates a boss.
> * **Parameters:**
>   * `name[]`: The playername the boss should have. See [SetPlayerName](http://wiki.sa-mp.com/wiki/SetPlayerName) for any restrictions.
> * **Return values:**
>   * `Valid bossid`: The function executed successfully.
>   * `FAI_INVALID_BOSS_ID`: The function failed to execute. [FAI_MAX_BOSSES](./Boss-defines#fai_max_bosses) limit was reached before, or [FCNPC_Create](https://github.com/Open-GTO/FCNPC#natives) failed.
> * **Notes:** The other settings have the following default values: 
>   * `fullName[]`: [FAI_INVALID_STRING](./Critical-defines). See [FAI_SetBossFullName](#fai_setbossfullname).
>   * `iconid`: [FAI_INVALID_ICON_ID](./Critical-defines). See [FAI_SetBossMapiconInfo](#fai_setbossmapiconinfo).
>   * `iconMarker`: 23 which is the [Skull/Loco](https://wiki.sa-mp.com/wiki/MapIcons) markerid. See [FAI_SetBossMapiconInfo](#fai_setbossmapiconinfo).
>   * `iconColor`: [0xff0000ff](http://www.colorpicker.com/FF0000). See [FAI_SetBossMapiconInfo](#fai_setbossmapiconinfo).
>   * `iconStyle`: [MAPICON_LOCAL](https://wiki.sa-mp.com/wiki/MapIconStyle). See [FAI_SetBossMapiconInfo](#fai_setbossmapiconinfo).
>   * `Float:maxHealth`: 100.0. See [FAI_SetBossMaxHealth](#fai_setbossmaxhealth) with `keepHealthPercent` false.
>   * `Float:rangeDisplay`: 0.0. See [FAI_SetBossDisplayRange](#fai_setbossdisplayrange).
>   * `Float:rangeAggro`: 20.0. See [FAI_SetBossAggroRange](#fai_setbossaggrorange) with `checkForTarget` false.
>   * `bool:displayIfDead`: true. See [FAI_SetBossDisplayIfDead](#fai_setbossdisplayifdead).
>   * `Float:currentHealth`: -1.0. See [FAI_SetBossCurrentHealth](#fai_setbosscurrenthealth) with `keepHealthPercent` false.
>   * `targetid`: INVALID_PLAYER_ID. See [FAI_SetBossTarget](#fai_setbosstarget) with `checkForAggroRange` false.
>   * `moveType`: [MOVE_TYPE_AUTO](https://github.com/Open-GTO/FCNPC#definitions). See [FAI_SetBossMoveInfo](#fai_setbossmoveinfo).
>   * `Float:moveSpeed`: [MOVE_SPEED_AUTO](https://github.com/Open-GTO/FCNPC#definitions). See [FAI_SetBossMoveInfo](#fai_setbossmoveinfo).
>   * `bool:moveUseMapAndreas`: false. See [FAI_SetBossMoveInfo](#fai_setbossmoveinfo).
>   * `Float:moveRadius`: 0.0. See [FAI_SetBossMoveInfo](#fai_setbossmoveinfo).
>   * `bool:moveSetAngle`: true. See [FAI_SetBossMoveInfo](#fai_setbossmoveinfo).
>   * `Float:rangedAttackRange`: 20.0. See [FAI_SetBossRangedAttackInfo](#fai_setbossrangedattackinfo).
>   * `rangedAttackDelay`: -1. See [FAI_SetBossRangedAttackInfo](#fai_setbossrangedattackinfo).
>   * `bool:rangedAttackSetAngle`: true. See [FAI_SetBossRangedAttackInfo](#fai_setbossrangedattackinfo).
>   * `Float:meleeAttackRange`: 1.0. See [FAI_SetBossMeleeAttackInfo](#fai_setbossmeleeattackinfo).
>   * `meleeAttackDelay`: -1. See [FAI_SetBossMeleeAttackInfo](#fai_setbossmeleeattackinfo).
>   * `bool:meleeAttackUseFightStyle`: false. See [FAI_SetBossMeleeAttackInfo](#fai_setbossmeleeattackinfo).
>   * `bool:allowNPCTargets`: true. See [FAI_SetBossAllowNPCTargets](#fai_setbossallownpctargets) with `checkForTarget` false.
>   * `behaviour`: [FAI_BOSS_BEHAVIOUR_NEUTRAL](./Behaviours#fai_boss_behaviour_neutral). See [FAI_SetBossBehaviour](#fai_setbossbehaviour) with `checkForTarget` false.

##### FAI_GetBossFullName
> * **Description:** Get a boss's fullName.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the fullName of.
>   * `name[]`: An array into which to store the fullName, passed by reference.
>   * `len`: The length of the string that should be stored. Recommended to be [FAI_MAX_BOSS_FULL_NAME](./Boss-defines#fai_max_boss_full_name).
> * **Return values:**
>   * `FullName length`: The function executed successfully.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossFullName
> * **Description:** Set a boss's fullName which is displayed in TextDraw 3.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the fullName of.
>   * `name[]`: The name to set. Max length is [FAI_MAX_BOSS_FULL_NAME](./Boss-defines#fai_max_boss_full_name). If [FAI_INVALID_STRING](./Critical-defines) is given, this will be set to be the same as the playerName. To give the boss no name, use a [null string](./Critical-defines) which is `""`.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_GetBossMapiconInfo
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

##### FAI_SetBossMapiconInfo
> * **Description:** Set a boss's iconid, iconMarker, iconColor and iconStyle which will display on the map at the bosses position. See [SetPlayerMapIcon](https://wiki.sa-mp.com/wiki/SetPlayerMapIcon). If [FAI_INVALID_ICON_ID](./Critical-defines) is used, no mapicon will display and the other values will be ignored.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the mapiconInfo of.
>   * `iconid`: The iconid to set. Defaults to [FAI_INVALID_ICON_ID](./Critical-defines).
>   * `iconMarker`: The iconMarker to set. Defaults to 23 which is the [Skull/Loco](https://wiki.sa-mp.com/wiki/MapIcons) markerid.
>   * `iconColor`: The iconColor to set. Defaults to [0xff0000ff](http://www.colorpicker.com/FF0000).
>   * `iconStyle`: The iconStyle to set. Defaults to [MAPICON_LOCAL](https://wiki.sa-mp.com/wiki/MapIconStyle).
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_GetBossMaxHealth
> * **Description:** Get a boss's maxHealth.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the maxHealth of.
>   * `&Float:health`: The variable into which to store the maxHealth, passed by reference.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossMaxHealth
> * **Description:** Set a boss's maxHealth.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the maxHealth of.
>   * `Float:health`: The maxHealth to set. If a value <= 0.0 was given, it will be reset to 0.0 and the boss will die immediately.
>   * `bool:keepHealthPercent `: Should [currentHealth](#fai_setbosscurrenthealth) be adapted? Defaults to false.
>      * `true`: This will update the boss's currentHealth as well so that the boss keeps the same health percentage. For example: maxHealth 500, currentHealth 200, percent is 0.4 &#10132; maxHealth set to 1000, currentHealth will change to 400, percent is still 0.4.
>      * `false`:
>        1. `Value > = currentHealth`: This will not change the boss's currentHealth. For example: maxHealth 500, currentHealth 200, percent is 0.4 &#10132; maxHealth set to 1000, currentHealth is still 200, percent is now 0.2.
>        2. `Value < currentHealth`: This will as well lower the boss's currentHealth to be equal to the value given, because a boss can't have more currentHealth than maxHealth. For example: maxHealth 500, currentHealth 200, percent is 0.4 &#10132; maxHealth set to 150, currentHealth will change to 150, percent is now 1.0.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.
> * **Notes:** When using very large values like >= 2 billion, bugs can occur due to [overflow](https://en.wikipedia.org/wiki/Arithmetic_overflow).

##### FAI_GetBossDisplayRange
> * **Description:** Get a boss's displayRange.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the displayRange of.
>   * `&Float:range`: The variable into which to store the displayRange, passed by reference.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossDisplayRange
> * **Description:** Set the range at which the boss's TextDraws should appear for a player.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the displayRange of.
>   * `Float:range`: The displayRange to set. If a value < 0.0 was given, it will be reset to 0.0. If the value is 0.0, the boss's TextDraws will never show.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_GetBossAggroRange
> * **Description:** Get a boss's aggroRange.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the aggroRange of.
>   * `&Float:range`: The variable into which to store the aggroRange, passed by reference.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossAggroRange
> * **Description:** Set the range at which a player [aggros](./Boss-callbacks#fai_onplayergetaggro) the boss.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the aggroRange of.
>   * `Float:range`: The aggroRange to set. If a value < 0.0 was given, it will be reset to 0.0. If the value is 0.0, no player will [take](./Boss-callbacks#fai_onplayergetaggro) aggro from the boss by approaching him.
>   * `bool:checkForTarget `: Should there be checked if the boss's target is still within this new aggroRange? Defaults to false.
>      * `true`:
>        1. `Target in range`: The target (if there is one) will keep aggro.
>        2. `Target not in range`: The target (if there is one) will [lose](./Boss-callbacks#fai_onplayerloseaggro) aggro.
>      * `false`: The target (if there is one) will keep aggro.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.
> * **Notes:**
>   * If aggroRange is 0.0, a target can still be set with [FAI_SetBossTarget](#fai_setbosstarget) or when the boss takes damage from a player. But the encounter will [stop](Boss-callbacks#fai_onbossencounterstart) when his current target becomes invalid.
>   * Setting the aggro has no effect if the boss's [behaviour](#fai_setbossbehaviour) is FRIENDLY.
>   * The aggroRange is different from the [ranged](#fai_setbossrangedattackinfo) and [melee](#fai_setbossmeleeattackinfo) attack ranges.

##### FAI_GetBossDisplayIfDead
> * **Description:** Get a boss's displayIfDead.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the displayIfDead of.
> * **Return values:**
>   * `1`: The function executed successfully. DisplayIfDead is true.
>   * `0`: The function executed successfully. DisplayIfDead is false.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossDisplayIfDead
> * **Description:** Set wether the boss's TextDraws should keep being shown to players when the boss is dead.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the displayIfDead of.
>   * `bool:displayIfDead`: True to keep displaying the TextDraws, false to do not.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.
> * **Notes:** Setting this option to true has no effect if the boss's [displayRange](#fai_getbossdisplayrange) is 0.

##### FAI_GetBossCurrentHealth
> * **Description:** Get a boss's currentHealth.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the currentHealth of.
>   * `&Float:health`: The variable into which to store the currentHealth, passed by reference.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossCurrentHealth
> * **Description:** Set a boss's currentHealth which is displayed in TextDraw 2 and represented by the TextDraw 0 health bar.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the currentHealth of.
>   * `Float:health`: The currentHealth to set. If a value < 0.0 was given, it will be reset to the boss's [maxHealth](#fai_setbossmaxhealth). If the value is 0.0, the boss will die immediately. 
>   * `bool:keepHealthPercent `: Should maxHealth be adapted? Defaults to false.
>      * `true`: This will update the boss's max health as well so that the boss keeps the same health percentage. For example: maxHealth 500, currentHealth 200, percent is 0.4 &#10132; currentHealth is set to 400, maxHealth will change to 1000, percent is still 0.4.
>      * `false`:
>        1. `Value <= maxHealth`: This will not change the boss's max health. For example: maxHealth 1500, currentHealth 600, percent is 0.4 &#10132; currentHealth set to 1000, maxHealth is still 1500, percent is now 0.66.
>        2. `Value >  maxHealth`: This will as well lower the boss's max health to be equal to the value given, because a boss can't have more currentHealth than maxHealth. For example: maxHealth 500, currentHealth 200, percent is 0.4 &#10132; currentHealth set to 600, maxHealth will change to 600, percent is now 1.0.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.
> * **Notes:** When using very large values like >= 2 billion, bugs can occur due to [overflow](https://en.wikipedia.org/wiki/Arithmetic_overflow).

##### FAI_GetBossTarget
> * **Description:** Get a boss's target.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the target of.
> * **Return values:**
>   * `Valid playerid`: The function executed successfully. The boss has a target.
>   * `INVALID_PLAYER_ID`: The function executed successfully. The boss has no target.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossTarget
> * **Description:** Set boss's target which he will move to and attack.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the target of.
>   * `playerid`: The target to set. Can be INVALID_PLAYER_ID.
>   * `bool:checkForAggroRange`: Should there be checked if this new target is within the aggroRange? Defaults to false.
>      * `true`:
>        1. `Target in range`: The old target (if there is one) will [lose](./Boss-callbacks#fai_onplayerloseaggro) aggro. The target will be set to the new target and the new target will [get](./Boss-callbacks#fai_onplayergetaggro) aggro. If there was no target before, the encounter will [start](Boss-callbacks#fai_onbossencounterstart). If the new target is INVALID_PLAYER_ID, the encounter will [stop](Boss-callbacks#fai_onbossencounterstop).
>        2. `Target not in range`: The target will not be set and the old target (if there is one) will keep aggro.
>      * `false`: See `Target in range`.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given, or old target was equal to the new target, or the player was not in aggro range when `checkForAggroRange` was true, or the player was invalid for the boss, or the player was not streamed in for the boss.

##### FAI_GetBossMoveInfo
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

##### FAI_SetBossMoveInfo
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
> * **Notes:** If `useMapAndreas` is true, [FAI_USE_MAP_ANDREAS](./General-defines#fai_use_map_andreas) must not be false to take effect.

##### FAI_GetBossRangedAttackInfo
> * **Description:** Get a boss's rangedAttackRange, rangedAttackDelay and rangedAttackSetAngle.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the rangedAttackInfo of.
>   * `&Float:range`: The variable into which to store the rangedAttackRange, passed by reference.
>   * `&delay`: The variable into which to store the rangedAttackDelay, passed by reference.
>   * `&bool:setAngle`: The variable into which to store the rangedAttackSetAngle, passed by reference.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossRangedAttackInfo
> * **Description:** Set a boss's rangedAttackRange, rangedAttackDelay and rangedAttackSetAngle which will determine his ranged attack settings. See [FCNPC_AimAtPlayer](https://github.com/Open-GTO/FCNPC#natives).
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the rangedAttackInfo of.
>   * `Float:range`: The rangedAttackRange to set. Defaults to 20.0. If the value is -1, the boss will never move while ranged attacking and will thus ranged attack from any distance.
>   * `delay`: The rangedAttackDelay to set. Defaults to -1.
>   * `bool:setAngle`: The rangedAttackSetAngle to set. Defaults to true.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.
> * **Notes:** The rangedAttackRange is different from the [aggro](#fai_setbossaggrorange) range.

##### FAI_GetBossMeleeAttackInfo
> * **Description:** Get a boss's meleeAttackRange, meleeAttackDelay and useFightStyle.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the meleeAttackInfo of.
>   * `&Float:range`: The variable into which to store the meleeAttackRange, passed by reference.
>   * `&delay`: The variable into which to store the meleeAttackDelay, passed by reference.
>   * `&bool:useFightStyle`: The variable into which to store the useFightStyle, passed by reference.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossMeleeAttackInfo
> * **Description:** Set a boss's meleeAttackRange, meleeAttackDelay and useFightStyle which will determine his melee attack settings. See [FCNPC_MeleeAttack](https://github.com/Open-GTO/FCNPC#natives).
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the meleeAttackInfo of.
>   * `Float:range`: The meleeAttackRange to set. Defaults to 1.0. If the value is -1, the boss will never move while melee attacking and will thus melee attack from any distance.
>   * `delay`: The meleeAttackDelay to set. Defaults to -1.
>   * `bool:useFightStyle `: The useFightStyle to set. Defaults to false.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.
> * **Notes:**
>   * If the boss should attack with the equipped melee weapon instead of with his fists, set `useFightStyle` to false. If the boss should attack with his fists, regardless if he has a melee weapon equipped, set `useFightStyle` to true.
>   * The meleeAttackRange is different from the [aggro](#fai_setbossaggrorange) range.

##### FAI_GetBossAllowNPCTargets
> * **Description:** Get a boss's allowNPCTargets.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the allowNPCTargets of.
> * **Return values:**
>   * `1`: The function executed successfully. AllowNPCTargets is true.
>   * `0`: The function executed successfully. AllowNPCTargets is false.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossAllowNPCTargets
> * **Description:** Set wether the boss can target NPC's.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the allowNPCTargets of.
>   * `bool:allowNPCTargets`: True to allow NPC targets, false to do not.
>   * `bool:checkForTarget`: Should there be checked if the boss's target is an NPC? Defaults to false.
>      * `true`:
>        1. `Target is not an NPC`: The target (if there is one) will keep aggro.
>        2. `Target is an NPC`: The target (if there is one) will [lose](./Boss-callbacks#fai_onplayerloseaggro) aggro.
>      * `false`: The target (if there is one) will keep aggro.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_GetBossBehaviour
> * **Description:** Get a boss's behaviour.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the behaviour of.
> * **Return values:**
>   * `Valid behaviour`: The function executed successfully.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### FAI_SetBossBehaviour
> * **Description:** Set wether the boss will attack on sight, on damage or not at all.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the behaviour of.
>   * `behaviour`: The [behaviour](./Behaviours) to set.
>   * `bool:checkForTarget`: Should there be checked if the boss's target is conform with the behaviour? Defaults to false.
>      * `true`:
>        1. `Behaviour is not FRIENDLY`: The target (if there is one) will keep aggro.
>        2. `Behaviour is FRIENDLY`: The target (if there is one) will [lose](./Boss-callbacks#fai_onplayerloseaggro) aggro.
>      * `false`: The target (if there is one) will keep aggro.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given, or an invalid behaviour was given.

##### FAI_DestroyBoss
> * **Description:** Destroys a boss that was created using one of the [FAI_CreateBoss](#fai_createbossfull) functions.
> * **Parameters:**
>   * `bossid`: The ID of the boss to destroy.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given.

##### FAI_DestroyAllBosses
> * **Description:** Destroys all bosses that were created using one of the [FAI_CreateBoss](#fai_createbossfull) functions. This function gets executed automatically when [OnFilterScriptExit](https://wiki.sa-mp.com/wiki/OnFilterScriptExit) is called, if the include is included in a filterscript, or when [OnGameModeExit](https://wiki.sa-mp.com/wiki/OnGameModeExit) is called, if the include is included in a gamemode.
> * **Parameters:** This function has no parameters.
> * **Return values:** This function always returns 1.

##### FAI_IsValidBoss
> * **Description:** Checks if a boss is created.
> * **Parameters:**
>   * `bossid`: The ID of the boss to check.
> * **Return values: (bool)**
>   * `true`: The boss is created.
>   * `false`: The boss is not created, or a bossid < 0 was given, or a bossid > = [FAI_MAX_BOSSES](./Boss-defines#fai_max_bosses) was given.

##### FAI_IsBossValidForPlayer
> * **Description:** Checks if a player is valid for a boss.
> * **Parameters:**
>   * `playerid`: The ID of the player to check if he is valid for the boss.
>   * `bossid`: The ID of the boss to check the player for.
> * **Return values: (bool)**
>   * `true`: The player is connected, the boss is valid, the player is not equal to the boss's npcid, (the boss is not dead or the boss's displayIfDead is true), (the player is no npc and his interior equals the boss's interior and his world equals the boss's world and his state is not equal to PLAYER_STATE_NONE and his state is not equal to PLAYER_STATE_WASTED and his state is not equal to PLAYER_STATE_SPAWNED and his state is not equal to PLAYER_STATE_SPECTATING and he hasn't got his game paused) or (the player is an npc created with FCNPC and he is valid and he is spawned and he is not dead and his interior equals the boss's interior and his world equals the boss's world).
>   * `false`: The player is not valid for the boss.

##### FAI_IsPlayerInDisplayRange
> * **Description:** Checks if a player is in the [displayRange](#fai_getbossdisplayrange) of a boss.
> * **Parameters:**
>   * `playerid`: The ID of the player to check.
>   * `bossid`: The ID of the boss to check.
> * **Return values: (bool)**
>   * `true`: The player is in the displayRange.
>   * `false`: The player is not in the displayRange, or the player is not connected or the boss is not valid or the player is not valid for the boss.

##### FAI_IsPlayerInAggroRange
> * **Description:** Checks if a player is in the [aggroRange](#fai_getbossaggrorange) of a boss.
> * **Parameters:**
>   * `playerid`: The ID of the player to check.
>   * `bossid`: The ID of the boss to check.
> * **Return values: (bool)**
>   * `true`: The player is in the aggroRange .
>   * `false`: The player is not in the aggroRange , or the player is not connected or the boss is not valid or the player is not valid for the boss.

##### FAI_BossHasMeleeWeapons
> * **Description:** Checks if a boss currently has a [melee weapon](https://wiki.sa-mp.com/wiki/Weapons) equipped.
> * **Parameters:**
>   * `bossid`: The ID of the boss to check.
> * **Return values: (bool)**
>   * `true`: The boss has a melee weapon equipped.
>   * `false`: The boss has no melee weapon equipped. Or an invalid bossid was given.

##### FAI_GetBossNPCID
> * **Description:** Get a boss's npcid/playerid.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the npcid of.
> * **Return values:**
>   * `Valid playerid`: The function executed successfully.
>   * `INVALID_PLAYER_ID`: The function failed to execute. An invalid bossid was given.

##### FAI_GetBossPlayerID
> * **Description:** See [FAI_GetBossNPCID](#fai_getbossnpcid).
> * **Parameters:** See [FAI_GetBossNPCID](#fai_getbossnpcid).
> * **Return values:** See [FAI_GetBossNPCID](#fai_getbossnpcid).

##### FAI_GetBossTextDraw
> * **Description:** Get one of a boss's TextDraw IDs.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the TextDraw of.
>   * `textdraw`: The TextDraw of the boss.
> * **Return values: (Text)**
>   * `Text:Valid TextDraw`: The function executed successfully.
>   * `Text:INVALID_TEXT_DRAW`: The function failed to execute. An invalid bossid was given, or a textdraw < 0 was given, or a textdraw > = [FAI_MAX_BOSS_TEXTDRAWS](./Critical-defines) was given.

##### FAI_GetBossCurrentHealthPercent
> * **Description:** Get a boss's currentHealthPercent which is displayed in TextDraw 1. This will be different from just using `currentHealth / maxHealth * 100`, because `floatround_ceil` is used for various reasons.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the currentHealthPercent of.
> * **Return values:**
>   * `Valid percent`: The function executed successfully.
>   * `-1`: The function failed to execute. An invalid bossid was given.

##### FAI_GetBossIDFromNPCID
> * **Description:** Get an npc's bossid.
> * **Parameters:**
>   * `playerid`: The ID of the npc to get the bossid of.
> * **Return values:**
>   * `Valid bossid`: NPC is a boss.
>   * `FAI_INVALID_BOSS_ID`: NPC is not a boss.

##### FAI_GetBossIDFromPlayerID
> * **Description:** See [FAI_GetBossIDFromNPCID](#fai_getbossidfromnpcid).
> * **Parameters:** See [FAI_GetBossIDFromNPCID](#fai_getbossidfromnpcid).
> * **Return values:** See [FAI_GetBossIDFromNPCID](#fai_getbossidfromnpcid).

##### FAI_DamageBoss
> * **Description:** Damage a boss.
> * **Parameters:**
>   * `bossid`: The ID of the boss to damage.
>   * `damagerid`: The ID of the player that gets credit for the damage. Can be INVALID_PLAYER_ID.
>   * `Float:amount`: The amount of damage to be afflicted.
> * **Return values:**
>   * `1`: The boss died because of the damage.
>   * `0`: The boss didn't die, or the boss is not valid, or the damagerid is not connected, or the boss is already dead, or the players's interior doesn't equal the boss's interior.
> * **Notes:** Internally, there will be checked if the boss's interior is equal to the players's interior, because the NPC is visible and thus damagable in other interiors.

##### FAI_HealBoss
> * **Description:** Heal a boss.
> * **Parameters:**
>   * `bossid`: The ID of the boss to heal.
>   * `healerid`: The ID of the player that gets credit for the healing. Can be INVALID_PLAYER_ID.
>   * `Float:amount`: The amount of healing to be afflicted.
> * **Return values:**
>   * `1`: The boss healed fully because of the healing.
>   * `0`: The boss didn't heal fully, or the boss is not valid, or the healerid is not connected, or the boss is dead.

##### FAI_IsEncounterStarted
> * **Description:** Checks if a boss encounter is [started](./Boss-callbacks#fai_onbossencounterstart).
> * **Parameters:**
>   * `bossid`: The ID of the boss to check the encounter state of.
> * **Return values: (bool)**
>   * `true`: The boss's encounter has started.
>   * `false`: The boss's encounter has not been started. Or an invalid bossid was given.

##### FAI_StopEncounter
> * **Description:** Stop an encounter of a boss.
> * **Parameters:**
>   * `bossid`: The ID of the boss to stop the encounter of.
> * **Return values:**
>   * `1`: The function executed successfully, regardless if the boss's encounter was started or not.
>   * `0`: An invalid bossid was given.