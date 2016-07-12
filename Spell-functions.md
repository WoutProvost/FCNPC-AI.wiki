* The castbar is shown a bit longer after the cast has finished. This can be changed by defining [WOW_CAST_BAR_SHOW_EXTRA_TIME](./General-defines#wow_cast_bar_show_extra_time) as 0.
* Cast progress is always a positive number and will always increase while casting (even if [WOW_SetSpellCastBarInverted](#wow_setspellcastbarinverted) or [WOW_SetSpellCastTimeInverted](#wow_setspellcasttimeinverted) are set to true). The representation on the TextDraw is just adapted.
* Instant spells don't show the cast bar for an additional time, regardless of the value of [WOW_CAST_BAR_SHOW_EXTRA_TIME](./General-defines#wow_cast_bar_show_extra_time).
* Instant spells don't increase the cast progress, because [WOW_OnBossStopCasting](./Casting-callbacks#wow_onbossstopcasting) will be called immediately after [WOW_OnBossStartCasting](./Casting-callbacks#wow_onbossstartcasting).

#####WOW_CreateSpellFull
>* **Description:** Creates a spell with customized settings.
>* **Parameters:** 
>  * `name[]`: See [WOW_SetSpellName](#wow_setspellname).
>  * `type`: See [WOW_SetSpellType](#wow_setspelltype). Defaults to [WOW_SPELL_TYPE_CUSTOM](./Spell-types).
>  * `castTime`: See [WOW_SetSpellCastTime](#wow_setspellcasttime) with `keepCastPercent` false. Defaults to 2000.
>  * `Float:amount`: See [WOW_SetSpellAmount](#wow_setspellamount). Defaults to 0.0.
>  * `percentType`: See [WOW_SetSpellPercentType](#wow_setspellpercenttype). Defaults to [WOW_PERCENT_TYPE_CUSTOM](./Percent-types).
>  * `castBarColorDark`: See [WOW_SetSpellCastBarColorDark](#wow_setspellcastbarcolordark). Defaults to [0x645005ff](http://www.colorpicker.com/645005).
>  * `castBarColorLight`: See [WOW_SetSpellCastBarColorLight](#wow_setspellcastbarcolorlight). Defaults to [0xb4820aff](http://www.colorpicker.com/B4820A).
>  * `bool:castBarInverted`: See [WOW_SetSpellCastBarInverted](#wow_setspellcastbarinverted) with `invertProgressMade` false. Defaults to false.
>  * `bool:castTimeInverted`: See [WOW_SetSpellCastTimeInverted](#wow_setspellcasttimeinverted) with `invertProgressMade` false. Defaults to false.
>  * `bool:canMove`: See [WOW_SetSpellCanMove](#wow_setspellcanmove). Defaults to false.
>  * `bool:canAttack`: See [WOW_SetSpellCanAttack](#wow_setspellcanattack). Defaults to false.
>  * `info[]`: See [WOW_SetSpellInfo](#wow_setspellinfo). Defaults to [WOW_INVALID_STRING](./Critical-defines).
>* **Return values:**  
>  * `Valid spellid`: The function executed successfully.
>  * `WOW_INVALID_SPELL_ID`: The function failed to execute. [WOW_MAX_SPELLS](./Spell-defines#wow_max_spells) limit was reached before.

#####WOW_CreateSpell
>* **Description:** Creates a spell with all settings as their default values.
>* **Parameters:** 
>  * `name[]`: See [WOW_CreateSpellFull](#wow_createspellfull).
>* **Return values:** See [WOW_CreateSpellFull](#wow_createspellfull).

#####WOW_GetSpellName
>* **Description:** Get a spell's name.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the name of.
>  * `name[]`: An array into which to store the name, passed by reference.
>  * `len`: The length of the string that should be stored. Recommended to be [WOW_MAX_SPELL_NAME](./Spell-defines#wow_max_spell_name).
>* **Return values:**  
>  * `Name length`: The function executed successfully.
>  * `-1`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellName
>* **Description:** Set a spell's name which is displayed in a TextDraw 6.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the name of.
>  * `name[]`: The name to set. Max length is [WOW_MAX_SPELL_NAME](./Spell-defines#wow_max_spell_name). Any string can be used, including a [null string](./Critical-defines) which is `""` and [WOW_INVALID_STRING](./Critical-defines).
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_GetSpellType
>* **Description:** Get a spell's type.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the type of.
>* **Return values:**  
>  * `Valid spell type`: The function executed successfully.
>  * `WOW_SPELL_TYPE_INVALID`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellType
>* **Description:** Set a spell's type.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the type of.
>  * `type`: The type to set.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given, or a type < 0 was given, or a type == [WOW_SPELL_TYPE_INVALID](./Critical-defines) was given.
>* **Notes:** You can use any positive integer as a type to use your own custom types, as long as they are different from the [default types](./Spell-types). If you don't know what type to use, use WOW_SPELL_TYPE_CUSTOM.

#####WOW_GetSpellCastTime
>* **Description:** Get a spell's castTime.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the castTime of.
>* **Return values:**  
>  * `CastTime > 0`: The function executed successfully. The spell is not instant.
>  * `CastTime == 0`: The function executed successfully. The spell is instant.
>  * `-1`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellCastTime
>* **Description:** Set a spell's castTime which is displayed in a TextDraw 7.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the castTime of.
>  * `castTime`: The castTime to set. If a value < 0 was given, it will be reset to 0 and the spell will be instant.
>  * `bool:keepCastPercent `: Should any boss that is casting this spell his [castProgress](./Casting-functions#wow_getbosscastingprogress) be adapted? Defaults to false.
>     * `true`: This will update any boss that is casting this spell his castProgress as well so that the boss keeps the same cast percentage. For example: castTime 500, castProgress 200, percent is 0.4 &#10132; castTime set to 1000, castProgress will change to 400, percent is still 0.4.
>     * `false`: 
>       1. `Value >= castProgress`: This will not change the boss's castProgress. For example: castTime 500, castProgress 200, percent is 0.4 &#10132; castTime set to 1000, castProgress is still 200, percent is now 0.2.
>       2. `Value < castProgress`: This will as well lower the boss's castProgress to be equal to the value given, because a boss can't have more castProgress than castTime. For example: castTime 500, castProgress 200, percent is 0.4 &#10132; castTime set to 150, castProgress will change to 150, percent is now 1.0. [WOW_OnBossStopCasting](./Casting-callbacks#wow_onbossstopcasting) gets called immediately with `castComplete` true. Cast bar starts [showing extra](./General-defines#wow_cast_bar_show_extra_time), except if `castTime` was 0 (instant).
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_GetSpellAmount
>* **Description:** Get a spell's amount.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the amount of.
>  * `&Float:amount`: The variable into which to store the amount, passed by reference.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellAmount
>* **Description:** Set a spell's amount.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the amount of.
>  * `Float:amount`: The amount to set. If a value < 0.0 was given, it will be reset to 0.0.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_GetSpellPercentType
>* **Description:** Get a spell's percentType.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the percentType of.
>* **Return values:**  
>  * `Valid percentType`: The function executed successfully.
>  * `WOW_PERCENT_TYPE_INVALID`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellPercentType
>* **Description:** Set a spell's percentType.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the percentType of.
>  * `type`: The percentType to set.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given, or a percentType < 0 was given, or a percentType == [WOW_PERCENT_TYPE_INVALID](./Critical-defines) was given.
>* **Notes:** You can use any positive integer as a type to use your own custom types, as long as they are different from the [default types](./Percent-types). If you don't know what type to use, use WOW_PERCENT_TYPE_CUSTOM.

#####WOW_GetSpellCastBarColorDark
>* **Description:** Get a spell's castBarColorDark.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the castBarColorDark of.
>* **Return values:**  
>  * `Valid color`: The function executed successfully.
>  * `-1`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellCastBarColorDark
>* **Description:** Set a spell's background color which is displayed in a TextDraw 4.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the castBarColorDark of.
>  * `color`: The castBarColorDark to set.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_GetSpellCastBarColorLight
>* **Description:** Get a spell's castBarColorLight.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the castBarColorLight of.
>* **Return values:**  
>  * `Valid color`: The function executed successfully.
>  * `-1`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellCastBarColorLight
>* **Description:** Set a spell's foreground color which is displayed in a TextDraw 5.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the castBarColorLight of.
>  * `color`: The castBarColorLight to set.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_GetSpellCastBarInverted
>* **Description:** Get a spell's castBarInverted.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the castBarInverted of.
>* **Return values:** 
>  * `1`: The function executed successfully. CastBarInverted is true.
>  * `0`: The function executed successfully. CastBarInverted is false.
>  * `-1`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellCastBarInverted
>* **Description:** Set wether the spell's cast bar TextDraw 5 should go from full to empty, instead of the normal empty to full.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the castBarInverted of.
>  * `bool:inverted`: True to invert the TextDraw, false to do not.
>  * `bool:invertProgressMade`: Should the boss's current [castProgress](./Casting-functions#wow_setbosscastingprogress) be inverted as well? Defaults to false.
>     * `true`: This will update any boss that is casting this spell his castProgress as well so that the bar remains in position. For example: castTime 500, castProgress 450, not inverted &#10132; invert, castProgress will change to 50, bar remains in position.
>     * `false`: This will not update any boss that is casting this spell his castProgress so that the bar inverts from big to small or vice versa. For example: castTime 500, castProgress 450, not inverted &#10132; invert, castProgress will stay 450, bar flips from big to small.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given, or the bar was already inverted when `inverted` was true, or the bar was already not inverted when `inverted` was false.

#####WOW_GetSpellCastTimeInverted
>* **Description:** Get a spell's castTimeInverted.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the castTimeInverted of.
>* **Return values:** 
>  * `1`: The function executed successfully. CastTimeInverted is true.
>  * `0`: The function executed successfully. CastTimeInverted is false.
>  * `-1`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellCastTimeInverted
>* **Description:** Set wether the spell's cast bar TextDraw 7 should go from [castTime](#wow_setspellcasttime) to 0, instead of the normal 0 to castTime.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the castTimeInverted of.
>  * `bool:inverted`: True to invert the TextDraw, false to do not.
>  * `bool:invertProgressMade`: Should the boss's current [castProgress](./Casting-functions#wow_setbosscastingprogress) be inverted as well? Defaults to false.
>     * `true`: This will update any boss that is casting this spell his castProgress as well so that the displayed castTime remains equal. For example: castTime 500, castProgress 450, not inverted &#10132; invert, castProgress will change to 50, castTime remains equal.
>     * `false`: This will not update any boss that is casting this spell his castProgress so that the displayed castTime inverts from big to small or vice versa. For example: castTime 500, castProgress 450, not inverted &#10132; invert, castProgress will stay 450, displayed castTime flips from big to small.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given, or the displayed castTime was already inverted when `inverted` was true, or the displayed castTime was already not inverted when `inverted` was false.

#####WOW_GetSpellCanMove
>* **Description:** Get a spell's canMove.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the canMove of.
>* **Return values:** 
>  * `1`: The function executed successfully. CanMove is true.
>  * `0`: The function executed successfully. CanMove is false.
>  * `-1`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellCanMove
>* **Description:** Set wether a boss can move while he is casting the spell.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the canMove of.
>  * `bool:canMove`: True if the boss can move while casting, false to do not.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_GetSpellCanAttack
>* **Description:** Get a spell's canAttack.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the canAttack of.
>* **Return values:** 
>  * `1`: The function executed successfully. CanAttack is true.
>  * `0`: The function executed successfully. CanAttack is false.
>  * `-1`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellCanAttack
>* **Description:** Set wether a boss can attack while he is casting the spell.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the canAttack of.
>  * `bool:canAttack`: True if the boss can attack while casting, false to do not.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_GetSpellInfo
>* **Description:** Get a spell's info.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the info of.
>  * `info[]`: An array into which to store the info, passed by reference.
>  * `len`: The length of the string that should be stored. Recommended to be [WOW_MAX_SPELL_INFO](./Spell-defines#wow_max_spell_info).
>* **Return values:**  
>  * `Info length`: The function executed successfully.
>  * `-1`: The function failed to execute. An invalid spellid was given.

#####WOW_SetSpellInfo
>* **Description:** Set a spell's info.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to set the info of.
>  * `info[]`: The info to set. Max length is [WOW_MAX_SPELL_INFO](./Spell-defines#wow_max_spell_info). If [WOW_INVALID_STRING](./Critical-defines) is given, the system will generate a spellInfo based on the other spell settings. To give the spell no info, use a [null string](./Critical-defines) which is `""`. 
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_DestroySpell
>* **Description:** Destroys a spell that was created using one of the [WOW_CreateSpell](#wow_createspellfull) functions.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to destroy.
>* **Return values:**  
>  * `1`: The function executed successfully.
>  * `0`: The function failed to execute. An invalid spellid was given.

#####WOW_DestroyAllSpells
>* **Description:** Destroys all spells that were created using one of the [WOW_CreateSpell](#wow_createspellfull) functions. This function gets executed automatically when [OnFilterScript](https://wiki.sa-mp.com/wiki/OnFilterScriptExit)/[OnGameMode](https://wiki.sa-mp.com/wiki/OnGameModeExit) Exit is called.
>* **Parameters:** This function has no parameters.
>* **Return values:** This function always returns 1.

#####WOW_IsValidSpell
>* **Description:** Checks if a spell is created.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to check.
>* **Return values: (bool)**  
>  * `true`: The spell is created.
>  * `false`: The spell is not created, or a spellid < 0 was given, or a spellid >= [WOW_MAX_SPELLS](./Spell-defines#wow_max_spells) was given.

#####WOW_SpellToString
>* **Description:** Get a spell's name + info.
>* **Parameters:** 
>  * `spellid`: The ID of the spell to get the name + info of.
>  * `string[]`: An array into which to store the name + info, passed by reference.
>  * `len`: The length of the string that should be stored. Recommended to be [WOW_MAX_SPELL_NAME + WOW_MAX_SPELL_INFO + 15](./Spell-defines#wow_max_spell_info).
>  * `bool:allowDefaultColors`: Should the string be colored with the system default colors. Defaults to true.
>* **Return values:**  
>  * `String length`: The function executed successfully.
>  * `-1`: The function failed to execute. An invalid spellid was given.