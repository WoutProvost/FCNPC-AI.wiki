#####WOW_StartBossCastingSpell
>* **Description:** Start a boss casting a spell.
>* **Parameters:** 
//TODO
>  * `bossid`: The ID of the boss to start the cast of.
>  * `spellid`: The ID of the spell to start the cast of.
>  * `targetid`: The ID of the spell to start the cast of. Can be INVALID_PLAYER_ID. Defaults to INVALID_PLAYER_ID.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid bossid was given, or an invalid spellid was given, or the boss is dead, or the boss is casting already, or target is invalid when `checkIfValid` is true.
>* **Notes:** When the spell is instant, [OW_OnBossStartCasting](./Casting-callbacks#wow_onbossstartcasting) and [WOW_OnBossStopCasting](./Casting-callbacks#wow_onbossstopcasting) will be called immediately after each other.

WOW_GetBossCastingSpell(bossid);
WOW_SetBossCastingSpell(bossid, spellid, bool:keepCastPercent = false);
WOW_GetBossCastingProgress(bossid);
WOW_SetBossCastingProgress(bossid, progress);
WOW_GetBossCastingTarget(bossid);
WOW_SetBossCastingTarget(bossid, targetid, bool:checkIfValid = false);
WOW_GetBossCastingExtraProgress(bossid);
WOW_SetBossCastingExtraProgress(bossid, progress);
WOW_StopBossCasting(bossid);
WOW_StopBossCastingSpell(bossid, spellid);
WOW_StopAllBossesCasting();
WOW_StopAllBossesCastingSpell(spellid);

bool:WOW_IsBossCasting(bossid);
bool:WOW_IsBossCastingSpell(bossid, spellid);

#####WOW_IsBossCastBarExtra
>* **Description:** Checks if a boss is showing the cast bar for the [additional time](./General-defines#wow_cast_bar_show_extra_time), regardless of the spell shown.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to check.
>* **Return values: (bool)**  
>  * `true`: The boss is showing the cast bar for the additional time.
>  * `false`: An invalid bossid was given, or an invalid spellid was given, or the cast bar is not showing for the additional time.
>* **Note:** When the boss is casting, this function will return false! Use [WOW_IsBossCasting](#wow_isbosscasting) instead.

#####WOW_IsBossCastBarExtraForSpell
>* **Description:** Checks if a boss is showing the cast bar for the [additional time](./General-defines#wow_cast_bar_show_extra_time) and the spell shown is a particular spell.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to check.
>  * `spellid`: The ID of the spell to check.
>* **Return values: (bool)**  
>  * `true`: The boss is showing the cast bar for the additional time and the spell shown is the given spell .
>  * `false`: An invalid bossid was given, or an invalid spellid was given, or the cast bar is not showing for the additional time, or the given spell is not the spell shown.
>* **Note:** When the boss is casting, this function will return false! Use [WOW_IsBossCastingSpell](#wow_isbosscastingspell) instead.