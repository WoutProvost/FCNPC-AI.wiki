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
bool:WOW_IsBossCastBarExtra(bossid);
bool:WOW_IsBossCastBarExtraForSpell(bossid, spellid);