All setters update the functionality without the need of recreating the boss/spell, the change gets executed immediately and any functionality that uses the feature gets updated automatically.

#####WOW_IsValidBoss
>* **Description:** Checks if a boss is created.
>* **Parameters:** 
>  * `bossid`: 	The ID of the boss to check.
>* **Return values:**  
>  * `true`: The boss is created.
>  * `false`: The boss is not created, or a bossid < 0 was given, or a bossid > WOW_MAX_BOSSES was given.

#####DestroyAllBosses
>* **Description:** Destroys all bosses that were created using one of the WOW_Create functions. This gets executed automatically when OnFilterScript/OnGameMode Exit is called.
>* **Parameters:** This function has no parameters.
>* **Return values:** This function always returns 1.

#####DestroyBoss
>* **Description:** Destroys a boss that was created using one of the WOW_Create functions.
>* **Parameters:** 
>  * `bossid`: 	The ID of the boss to check.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid bossid was given.

native WOW_CreateBoss(name[]);
native WOW_CreateBossFull(name[], fullName[] = WOW_INVALID_STRING, iconid = WOW_INVALID_ICON_ID, iconMarker = 23, iconColor = 0xff0000ff, iconStyle = MAPICON_LOCAL, Float:maxHealth = 100000.0, Float:rangeDisplay = 100.0, Float:rangeAggro = 20.0, bool:displayIfDead = true, Float:currentHealth = maxHealth, targetid = INVALID_PLAYER_ID, bool:checkForAggroRange = false, moveType = MOVE_TYPE_SPRINT, Float:moveSpeed = 0.5, Float:moveRadius = 0.0, bool:moveSetAngle = true,
Float:rangedAttackDistance = 20.0, rangedAttackDelay = 0, bool:rangedAttackSetAngle = true, Float:meleeAttackDistance = 1.0, meleeAttackDelay = -1, bool:meleeAttackUseFightStyle = true);