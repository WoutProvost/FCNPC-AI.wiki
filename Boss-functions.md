All setters update the functionality without the need of recreating the boss/spell, the change gets executed immediately and any functionality that uses the feature gets updated automatically.

#####WOW_IsValidBoss
>* **Description:** Checks if a boss is created.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to check.
>* **Return values:**  
>  * `true`: The boss is created.
>  * `false`: The boss is not created, or a bossid < 0 was given, or a bossid >= WOW_MAX_BOSSES was given.

#####WOW_DestroyAllBosses
>* **Description:** Destroys all bosses that were created using one of the WOW_Create functions. This gets executed automatically when OnFilterScript/OnGameMode Exit is called.
>* **Parameters:** This function has no parameters.
>* **Return values:** This function always returns 1.

#####WOW_DestroyBoss
>* **Description:** Destroys a boss that was created using one of the WOW_Create functions.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to destroy.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid bossid was given.

#####WOW_CreateBoss
>* **Description:** Creates a boss with all settings as their default values.
>* **Parameters:** 
>  * `name`: The playername the boss should have. See [SetPlayerName](http://wiki.sa-mp.com/wiki/SetPlayerName) for any restrictions.
>* **Return values:**  
>  * `Valid bossid`: The function executed successfully.
>  * `WOW_INVALID_BOSS_ID`: The function failed to execute. The boss limit (WOW_MAX_BOSSES) was reached, or FCNPC_Create failed.

#####WOW_CreateBossFull
>* **Description:** Creates a boss with customized settings.
>* **Parameters:** 
>  * `name`: See [WOW_CreateBoss](#wow_createboss).
>  * `fullname`: See [WOW_SetBossFullName](#wow_setbossfullname). The name to display in the TextDraw. Defaults to WOW_INVALID_STRING. If a [null string](./Critical-defines) or WOW_INVALID_STRING is given, this will be set to be the same as the `name` parameter.
>  * `iconid`: See [WOW_SetBossMapiconInfo](#wow_setbossmapiconinfo). See [SetPlayerMapIcon](https://wiki.sa-mp.com/wiki/SetPlayerMapIcon) iconid. Defaults to WOW_INVALID_ICON_ID. If WOW_INVALID_ICON_ID is used, no mapicon will display.
>  * `iconMarker`: See [WOW_SetBossMapiconInfo](#wow_setbossmapiconinfo). See [SetPlayerMapIcon](https://wiki.sa-mp.com/wiki/SetPlayerMapIcon) markertype. Defaults to 23 (Skull or Loco marker).
>  * `iconColor`: See [WOW_SetBossMapiconInfo](#wow_setbossmapiconinfo). See [SetPlayerMapIcon](https://wiki.sa-mp.com/wiki/SetPlayerMapIcon) color. Defaults to 0xff0000ff (white).
>  * `iconStyle`: See [WOW_SetBossMapiconInfo](#wow_setbossmapiconinfo). See [SetPlayerMapIcon](https://wiki.sa-mp.com/wiki/SetPlayerMapIcon) style. Defaults to MAPICON_LOCAL.
>  * `maxHealth`: See [WOW_SetBossMaxHealth](#wow_setbossmaxhealth) with `keepHealthPercent` false. The maximum health the boss should have. Defaults to 100000.0.
>  * `rangeDisplay`: See [WOW_SetBossDisplayRange](#wow_setbossdisplayrange). The range at which the boss's TextDraws should appear for a player. Defaults to 100.0.
>  * `rangeAggro`: See [WOW_SetBossAggroRange](#wow_setbossaggrorange) with `checkForTarget` false. The range at which a player aggros the boss. Defaults to 20.0.
>  * `displayIfDead`: See [WOW_SetBossDisplayIfDead](#wow_setbossdisplayifdead). Display the boss's TextDraws when he is dead. Defaults to true.
>  * `currentHealth`: See [WOW_SetBossCurrentHealth](#wow_setbosscurrenthealth) with `keepHealthPercent` false. The current health the boss should have. Defaults to -1.0. Set to the `maxHealth` parameter if -1.0 is used.
>  * `targetid`: See [WOW_SetBossTarget](#wow_setbosstarget) with `checkIfValid` false and  with `checkForAggroRange` false. The player the boss should attack. Defaults to INVALID_PLAYER_ID.
>  * `moveType`: See [WOW_SetBossMoveInfo](#wow_setbossmoveinfo). See [FCNPC_GoToPlayer](https://github.com/Open-GTO/FCNPC#natives). Defaults to MOVE_TYPE_SPRINT.
>  * `moveSpeed`: See [WOW_SetBossMoveInfo](#wow_setbossmoveinfo). See [FCNPC_GoToPlayer](https://github.com/Open-GTO/FCNPC#natives). Defaults to 0.5.
>  * `moveRadius`: See [WOW_SetBossMoveInfo](#wow_setbossmoveinfo). See [FCNPC_GoToPlayer](https://github.com/Open-GTO/FCNPC#natives). Defaults to 0.0.
>  * `moveSetAngle`: See [WOW_SetBossMoveInfo](#wow_setbossmoveinfo). See [FCNPC_GoToPlayer](https://github.com/Open-GTO/FCNPC#natives). Defaults to true.
>  * `rangedAttackDistance`: See [WOW_SetBossRangedAttackInfo](#wow_setbossrangedattackinfo). See [FCNPC_AimAtPlayer](https://github.com/Open-GTO/FCNPC#natives). Defaults to 20.0.
>  * `rangedAttackDelay`: See [WOW_SetBossRangedAttackInfo](#wow_setbossrangedattackinfo). See [FCNPC_AimAtPlayer](https://github.com/Open-GTO/FCNPC#natives). Defaults to 0.
>  * `rangedAttackSetAngle`: See [WOW_SetBossRangedAttackInfo](#wow_setbossrangedattackinfo). See [FCNPC_AimAtPlayer](https://github.com/Open-GTO/FCNPC#natives). Defaults to true.
>  * `meleeAttackDistance`: See [WOW_SetBossMeleeAttackInfo](#wow_setbossmeleeattackinfo). See [FCNPC_MeleeAttack](https://github.com/Open-GTO/FCNPC#natives). Defaults to 1.0.
>  * `meleeAttackDelay`: See [WOW_SetBossMeleeAttackInfo](#wow_setbossmeleeattackinfo). See [FCNPC_MeleeAttack](https://github.com/Open-GTO/FCNPC#natives). Defaults to -1.
>  * `meleeAttackUseFightStyle`: See [WOW_SetBossMeleeAttackInfo](#wow_setbossmeleeattackinfo). See [FCNPC_MeleeAttack](https://github.com/Open-GTO/FCNPC#natives). Defaults to true.
>* **Return values:** See [WOW_CreateBoss](#wow_createboss).

WOW_GetBossFullName(bossid, name[], len);
WOW_SetBossFullName(bossid, name[]);
WOW_GetBossMapiconInfo(bossid, &iconid, &iconMarker, &iconColor, &iconStyle);
WOW_SetBossMapiconInfo(bossid, iconid, iconMarker, iconColor, iconStyle);