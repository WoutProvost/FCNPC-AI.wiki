* The castbar is shown a bit longer after the cast has finished. This can be changed by defining [WOW_CAST_BAR_SHOW_EXTRA_TIME](./General-defines#wow_cast_bar_show_extra_time) as 0.
* Cast progress is always a positive number and will always increase while casting (even if [WOW_SetSpellCastBarInverted](#wow_setspellcastbarinverted) or [WOW_SetSpellCastTimeInverted](#wow_setspellcasttimeinverted) are set to true). The representation on the TextDraw is just adapted.

#####WOW_IsValidSpell
>* **Description:** Checks if a spell is created.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to check.
>* **Return values:**  
>  * `true`: The spell is created.
>  * `false`: The spell is not created, or a spellid < 0 was given, or a spellid >= [WOW_MAX_SPELLS](./Spell-defines#wow_max_spells) was given.

#####WOW_DestroyAllSpells
>* **Description:** Destroys all spells that were created using one of the WOW_CreateSpell functions. This function gets executed automatically when [OnFilterScript](https://wiki.sa-mp.com/wiki/OnFilterScriptExit)/[OnGameMode](https://wiki.sa-mp.com/wiki/OnGameModeExit) Exit is called.
>* **Parameters:** This function has no parameters.
>* **Return values:** This function always returns 1.

#####WOW_DestroySpell
>* **Description:** Destroys a spell that was created using one of the [WOW_CreateSpell](#wow_createspell) functions.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to destroy.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_CreateSpell
>* **Description:** Creates a spell with all settings as their default values.
>* **Parameters:** 
>  * `name`: The playername the spell should have.
>* **Return values:**  
>  * `Valid spellid`: The function executed successfully.
>  * `WOW_INVALID_SPELL_ID`: The function failed to execute. [WOW_MAX_SPELLS](./Spell-defines#wow_max_spells) limit was reached before.