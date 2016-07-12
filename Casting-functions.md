* The castbar is shown a bit longer after the cast has finished. This can be changed by defining [WOW_CAST_BAR_SHOW_EXTRA_TIME](./General-defines#wow_cast_bar_show_extra_time) as 0.
* Cast progress is always a positive number and will always increase while casting (even if [WOW_SetSpellCastBarInverted](#wow_setspellcastbarinverted) or [WOW_SetSpellCastTimeInverted](#wow_setspellcasttimeinverted) are set to true). The representation on the TextDraw is just adapted.
* Instant spells don't show the cast bar for an additional time, regardless of the value of [WOW_CAST_BAR_SHOW_EXTRA_TIME](./General-defines#wow_cast_bar_show_extra_time).
* Instant spells don't increase the cast progress, because [WOW_OnBossStopCasting](./Casting-callbacks#wow_onbossstopcasting) will be called immediately after [WOW_OnBossStartCasting](./Casting-callbacks#wow_onbossstartcasting).

#####WOW_StartBossCastingSpell
>* **Description:** Start a boss casting a spell.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to start the cast of.
>  * `spellid`: The ID of the spell to start the cast of.
>  * `targetid`: The ID of the player the spell should be cast on. Can be INVALID_PLAYER_ID. Defaults to INVALID_PLAYER_ID.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid bossid was given, or an invalid spellid was given, or the boss is dead, or the boss is casting already, or the player is not connected (except INVALID_PLAYER_ID).
>* **Notes:** The spell will not be replaced when another spell is currently being cast. Use [WOW_StopBossCasting](#wow_stopbosscasting) first or [WOW_SetBossCastingSpell](#wow_setbosscastingspell) instead. The spell will be replaced when the cast bar is still shown for the [additional time](./General-defines#wow_cast_bar_show_extra_time). When the spell is instant, [WOW_OnBossStopCasting](./Casting-callbacks#wow_onbossstopcasting) will be called immediately after [WOW_OnBossStartCasting](./Casting-callbacks#wow_onbossstartcasting) and the cast bar is not shown for the additional time.

#####WOW_GetBossCastingSpell
>* **Description:** Get a boss's casting spell.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to get the casting spell of.
>* **Return values:**  
>  * `Valid spellid`: The function executed successfully. A spell is being cast.
>  * `-1`: The function failed to execute. An invalid bossid was given, or the boss wasn't casting.
>* **Notes:** If the cast bar is still shown for the [additional time](./General-defines#wow_cast_bar_show_extra_time), the boss isn't casting anymore! This function will not work with instants, because the spell is finished immediately.

#####WOW_SetBossCastingSpell
>* **Description:** Replace a boss's spell he is casting, with another spell.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to set the casting spell of.
>  * `spellid`: The ID of the spell to set.
>  * `bool:keepCastPercent`: Should the boss's [castProgress](#wow_getbosscastingprogress) be adapted? Defaults to false.

TODO
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid bossid was given, or an invalid spellid was given, or the boss is
dead, or the boss is not casting.
>* **Notes:** If the cast bar is still shown for the [additional time](./General-defines#wow_cast_bar_show_extra_time), the boss isn't casting anymore! Use [WOW_StartBossCastingSpell](#wow_startbosscastingspell) instead. This function will not work with instants, because the spell is finished immediately.

#####WOW_GetBossCastingProgress
>* **Description:** Get a boss's casting progress.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to get the casting progress of.
>* **Return values:**  
>  * `Valid progress`: The function executed successfully. A spell is being cast.
>  * `-1`: The function failed to execute. An invalid bossid was given, or the boss wasn't casting.
>* **Notes:** If the cast bar is still shown for the [additional time](./General-defines#wow_cast_bar_show_extra_time), the boss isn't casting anymore! Use [WOW_GetBossCastingExtraProgress](#wow_getbosscastingextraprogress) instead. This function will not work with instants, because the spell is finished immediately.

#####WOW_SetBossCastingProgress
>* **Description:** Change a boss's castProgress of a spell he is casting.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to set the castProgress of.
>  * `progress`: The castProgress to set.

TODO
progress < 0 e.a.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid bossid was given, or the boss is dead, or the boss is not casting.
>* **Notes:** If the cast bar is still shown for the [additional time](./General-defines#wow_cast_bar_show_extra_time), the boss isn't casting anymore! Use [WOW_SetBossCastingExtraProgress](#wow_setbosscastingextraprogress) instead. This function will not work with instants, because the spell is finished immediately.

#####WOW_GetBossCastingTarget
>* **Description:** Get a boss's casting target.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to get the casting target of.
>* **Return values:**  
>  * `Valid target`: The function executed successfully. A spell is being cast on a player.
>  * `INVALID_PLAYER_ID`: The function executed successfully. A spell is being cast on a nobody.
>  * `-1`: The function failed to execute. An invalid bossid was given, or the boss wasn't casting.
>* **Notes:** If the cast bar is still shown for the [additional time](./General-defines#wow_cast_bar_show_extra_time), the boss isn't casting anymore! This function will not work with instants, because the spell is finished immediately.

#####WOW_SetBossCastingTarget

TODO
bossid, targetid, bool:checkIfValid = false

#####WOW_GetBossCastingExtraProgress
>* **Description:** Get a boss's casting extra progress.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to get the casting extra progress of.
>* **Return values:**  
>  * `Valid extra progress`: The function executed successfully. The cast bar is being shown for the [additional time](./General-defines#wow_cast_bar_show_extra_time).
>  * `-1`: The function failed to execute. An invalid bossid was given, or the cast bar was not being shown for the additional time.
>* **Notes:** If the cast bar is not shown for the [additional time](./General-defines#wow_cast_bar_show_extra_time), but the boss is casting, use [WOW_GetBossCastingProgress](#wow_getbosscastingprogress) instead! This function will not work with instants, because the cast bar is not shown extra with instants.

#####WOW_SetBossCastingExtraProgress

TODO
bossid, progress

#####WOW_StopAllBossesCasting
>* **Description:** Stops all bosses from casting, regardless of the spell that they are casting.
>* **Parameters:** This function has no parameters.
>* **Return values:** This function always returns 1.

#####WOW_StopAllBossesCastingSpell
>* **Description:** Stops all bosses from casting a particular spell.
>* **Parameters:**
>  * `spellid`: The ID of the spell that should stop being cast by all bosses (if they are casting it).
>* **Return values:**
>  * `1`: All bosses stopped casting the given spell.
>  * `0`: An invalid spellid was given.

#####WOW_StopBossCasting
>* **Description:** Stops a boss casting, regardless of the spell that is being cast.
>* **Parameters:** 
>  * `bossid`: The ID of the boss that should stop casting (if he is casting).
>* **Return values:** 
>  * `1`: If the boss was casting, he stops casting and [WOW_OnBossStopCasting](./Casting-callbacks#wow_onbossstopcasting) is called with `castComplete` false.
>  * `0`: An invalid bossid was given, or an invalid spellid was given.
>* **Note:** If the boss was not casting, WOW_OnBossStopCasting will not be called.

#####WOW_StopBossCastingSpell
>* **Description:** Stops a boss casting a particular spell.
>* **Parameters:** 
>  * `bossid`: The ID of the boss that should stop casting (if he is casting).
>  * `spellid`: The ID of the spell that the boss should stop casting.
>* **Return values:** 
>  * `1`: If the boss was casting the given spell, he stops casting and [WOW_OnBossStopCasting](./Casting-callbacks#wow_onbossstopcasting) is called with `castComplete` false.
>  * `0`: An invalid bossid was given, or an invalid spellid was given, or the given spell is not the spell that is being cast.
>* **Note:** If the boss was not casting the given spell, WOW_OnBossStopCasting will not be called.

#####WOW_IsBossCasting
>* **Description:** Checks if a boss is casting, regardless of the spell that is being cast.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to check.
>* **Return values: (bool)**  
>  * `true`: The boss is casting.
>  * `false`: An invalid bossid was given, or an invalid spellid was given, or the boss is not casting.
>* **Note:** When the boss has finished casting, but the cast bar is still shown for the [additional time](./General-defines#wow_cast_bar_show_extra_time), this function will return false! Use [WOW_IsBossCastBarExtra](#wow_isbosscastbarextra) instead.

#####WOW_IsBossCastingSpell
>* **Description:** Checks if a boss is casting a particular spell.
>* **Parameters:** 
>  * `bossid`: The ID of the boss to check.
>  * `spellid`: The ID of the spell to check.
>* **Return values: (bool)**  
>  * `true`: The boss is casting the given spell.
>  * `false`: An invalid bossid was given, or an invalid spellid was given, or the boss is not casting, or the given spell is not the spell that is being cast.
>* **Note:** When the boss has finished casting, but the cast bar is still shown for the [additional time](./General-defines#wow_cast_bar_show_extra_time), this function will return false! Use [WOW_IsBossCastBarExtraForSpell](#wow_isbosscastbarextraforspell) instead.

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
>  * `true`: The boss is showing the cast bar for the additional time and the spell shown is the given spell.
>  * `false`: An invalid bossid was given, or an invalid spellid was given, or the cast bar is not showing for the additional time, or the given spell is not the spell shown.
>* **Note:** When the boss is casting, this function will return false! Use [WOW_IsBossCastingSpell](#wow_isbosscastingspell) instead.