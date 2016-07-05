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
>  * `name`: The playername the boss should have. See [SetPlayerName](http://wiki.sa-mp.com/wiki/SetPlayerName) for any restrictions.
>  * `fullname`: The name to display in the TextDraw. Defaults to WOW_INVALID_STRING. If a [null string](https://wiki.sa-mp.com/wiki/Isnull) or WOW_INVALID_STRING is given, this will be set to be the same as the `name` parameter.
>  * `iconid`: See [SetPlayerMapIcon](https://wiki.sa-mp.com/wiki/SetPlayerMapIcon) iconid. Defaults to WOW_INVALID_ICON_ID. If WOW_INVALID_ICON_ID is used, no mapicon will display.
>  * `iconMarker`: See [SetPlayerMapIcon](https://wiki.sa-mp.com/wiki/SetPlayerMapIcon) markertype. Defaults to 23 (Skull or Loco marker).
>  * `iconColor`: See [SetPlayerMapIcon](https://wiki.sa-mp.com/wiki/SetPlayerMapIcon) color. Defaults to 0xff0000ff (white).
>  * `iconStyle`: See [SetPlayerMapIcon](https://wiki.sa-mp.com/wiki/SetPlayerMapIcon) style. Defaults to MAPICON_LOCAL.
>  * `maxHealth`: Defaults to 100000.0.
>  * `rangeDisplay`: Defaults to 100.0.
>  * `rangeAggro`: Defaults to 20.0.
>  * `displayIfDead`: Defaults to true.
>  * `currentHealth`: Defaults to -1.0. Set to the `maxHealth` parameter if -1.0 is used.
>  * `targetid`: Defaults to INVALID_PLAYER_ID.
>  * `checkForAggroRange`: Defaults to false.
>  * `moveType`: Defaults to MOVE_TYPE_SPRINT.
>  * `moveSpeed`: Defaults to 0.5.
>  * `moveRadius`: Defaults to 0.0.
>  * `bool:moveSetAngle`: Defaults to true.
>  * `Float:rangedAttackDistance`: Defaults to 20.0.
>  * `rangedAttackDelay`: Defaults to 0.
>  * `rangedAttackSetAngle`: Defaults to true.
>  * `meleeAttackDistance`: Defaults to 1.0.
>  * `meleeAttackDelay`: Defaults to -1.
>  * `meleeAttackUseFightStyle`: Defaults to true.
>* **Return values:**  
>  * `Valid bossid`: The function executed successfully.
>  * `WOW_INVALID_BOSS_ID`: The function failed to execute. The boss limit (WOW_MAX_BOSSES) was reached, or FCNPC_Create failed.