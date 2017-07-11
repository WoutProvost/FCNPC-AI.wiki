[Home](Home) ▸ [Functions](Functions) ▸ **Casting functions**

* The castbar is shown a bit longer after the cast has finished. This can be changed by defining [FAI_CAST_BAR_SHOW_EXTRA_TIME](./General-defines#fai_cast_bar_show_extra_time) as 0.
* Instant spells don't show the cast bar for an additional time, regardless of the value of [FAI_CAST_BAR_SHOW_EXTRA_TIME](./General-defines#fai_cast_bar_show_extra_time).
* Instant spells don't increase the cast progress, because [FAI_OnBossStopCasting](./Casting-callbacks#fai_onbossstopcasting) will be called immediately after [FAI_OnBossStartCasting](./Casting-callbacks#fai_onbossstartcasting).
* If the cast bar is still shown for the [additional time](./General-defines#fai_cast_bar_show_extra_time), the boss isn't casting anymore!

##### FAI_StartBossCastingSpell
> * **Description:** Start a boss casting a spell.
> * **Parameters:**
>   * `bossid`: The ID of the boss to start the cast of.
>   * `spellid`: The ID of the spell to start the cast of.
>   * `targetid`: The ID of the player the spell should be cast on. Can be INVALID_PLAYER_ID. Defaults to INVALID_PLAYER_ID.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given, or an invalid spellid was given, or the boss is dead, or the boss is casting already, or the player is not connected (except INVALID_PLAYER_ID).
> * **Notes:** The spell will not be replaced when another spell is currently being cast. Use [FAI_StopBossCasting](#fai_stopbosscasting) first or [FAI_SetBossCastingSpell](#fai_setbosscastingspell) instead. The spell will be replaced when the cast bar is still shown for the [additional time](./General-defines#fai_cast_bar_show_extra_time).

##### FAI_GetBossCastingSpell
> * **Description:** Get a boss's casting spell.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the casting spell of.
> * **Return values:**
>   * `Valid spellid`: The function executed successfully. A spell is being cast.
>   * `-1`: The function failed to execute. An invalid bossid was given, or the boss wasn't casting.

##### FAI_SetBossCastingSpell
> * **Description:** Replace a boss's spell he is casting, with another spell. The [casting target](#fai_getbosscastingtarget) doesn't change.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the casting spell of.
>   * `spellid`: The ID of the spell to set.
>   * `bool:keepCastPercent`: Should the boss's [castProgress](#fai_getbosscastingprogress) be adapted? Defaults to false.
>      * `true`: This will update the boss's castProgress as well so that the boss keeps the same cast percentage. For example: castTime spell1 500, castProgress 200, percent is 0.4 &#10132; castTime spell2 1000, castProgress will change to 400, percent is still 0.4.
>      * `false`:
>        1. `CastTime spell2 >  castProgress`: This will not change the boss's castProgress. For example: castTime spell1 500, castProgress 200, percent is 0.4 &#10132; castTime spell2 1000, castProgress is still 200, percent is now 0.2.
>        2. `CastTime spell2 <= castProgress`: This will as well lower the boss's castProgress to be equal to the [castTime](./Spell-functions#fai_setspellcasttime) of the new spell, because a boss can't have more castProgress than castTime. For example: castTime spell1 500, castProgress 200, percent is 0.4 &#10132; castTime spell2 150, castProgress will change to 150, percent is now 1.0. [FAI_OnBossStopCasting](./Casting-callbacks#fai_onbossstopcasting) gets called immediately with `castComplete` true. Cast bar starts [showing extra](./General-defines#fai_cast_bar_show_extra_time) (if showExtraTime >  0), except if the castTime of the new spell was 0 (instant).
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given, or an invalid spellid was given, or the boss is
dead, or the boss is not casting.

##### FAI_GetBossCastingProgress
> * **Description:** Get a boss's casting progress.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the casting progress of.
> * **Return values:**
>   * `Valid progress`: The function executed successfully. A spell is being cast.
>   * `-1`: The function failed to execute. An invalid bossid was given, or the boss wasn't casting.

##### FAI_SetBossCastingProgress
> * **Description:** Change a boss's castProgress of a spell he is casting.
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the castProgress of.
>   * `progress`: The castProgress to set. If a value < 0 was given, it will be reset to 0.
>      * `Value < castTime`: The castProgress will be set to the given value.
>      * `Value > = castTime`: The castProgress will be set to the [castTime](./Spell-functions#fai_setspellcasttime), because a boss can't have more castProgress than castTime. For example: castTime 500, castProgress 200 &#10132; castProgress set to 550, castProgress will change to 500. [FAI_OnBossStopCasting](./Casting-callbacks#fai_onbossstopcasting) gets called immediately with `castComplete` true. Cast bar starts [showing extra](./General-defines#fai_cast_bar_show_extra_time) (if showExtraTime >  0), except if `castTime` was 0 (instant).
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given, or the boss is dead, or the boss is not casting.
> * **Notes:**
>   * Cast progress is always a positive number and will always increase while casting (even if [FAI_SetSpellCastBarInverted](./Spell-functions#fai_setspellcastbarinverted) or [FAI_SetSpellCastTimeInverted](./Spell-functions#fai_setspellcasttimeinverted) are set to true). The representation on the TextDraw is just adapted.

##### FAI_GetBossCastingTarget
> * **Description:** Get a boss's casting target. This is not the same as the [boss's target](./Boss-functions#fai_setbosstarget).
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the casting target of.
> * **Return values:**
>   * `Valid target`: The function executed successfully. A spell is being cast on a player.
>   * `INVALID_PLAYER_ID`: The function executed successfully. A spell is being cast on nobody.
>   * `-1`: The function failed to execute. An invalid bossid was given, or the boss wasn't casting.

##### FAI_SetBossCastingTarget
> * **Description:** Change a boss's casting target of a spell he is casting. This is not the same as the [boss's target](./Boss-functions#fai_setbosstarget).
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the casting target of.
>   * `targetid`: The ID of the player to set.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given, or the boss is dead, or the boss is not casting, or the player is not connected (except INVALID_PLAYER_ID).
> * **Notes:** The target doesn't have to be valid for the boss, doesn't have to be streamed in for the boss and doesn't have to be within the aggro range of the boss.

##### FAI_GetBossCastingExtraProgress
> * **Description:** Get a boss's casting extra progress.
> * **Parameters:**
>   * `bossid`: The ID of the boss to get the casting extra progress of.
> * **Return values:**
>   * `Valid extra progress`: The function executed successfully. The cast bar is being shown for the [additional time](./General-defines#fai_cast_bar_show_extra_time).
>   * `-1`: The function failed to execute. An invalid bossid was given, or the cast bar was not being shown for the additional time (this includes when the boss is still casting).

##### FAI_SetBossCastingExtraProgress
> * **Description:** Change a boss's casting extra progress of a spell that is still showing for the [additional time](./General-defines#fai_cast_bar_show_extra_time).
> * **Parameters:**
>   * `bossid`: The ID of the boss to set the casting extra progress of.
>   * `progress`: The casting extra progress to set. If a value < 0 was given, it will be reset to 0.
>      * `Value < FAI_CAST_BAR_SHOW_EXTRA_TIME`: The casting extra progress will be set to the given value.
>      * `Value > = FAI_CAST_BAR_SHOW_EXTRA_TIME`: The casting extra progress will be set to [FAI_CAST_BAR_SHOW_EXTRA_TIME](./General-defines#fai_cast_bar_show_extra_time), because a boss can't have more casting extra progress than FAI_CAST_BAR_SHOW_EXTRA_TIME. For example: showExtraTime 500, showExtraProgress 200 &#10132; showExtraProgress set to 550, showExtraProgress will change to 500. The cast bar will disappear immediately.
> * **Return values:**
>   * `1`: The function executed successfully.
>   * `0`: The function failed to execute. An invalid bossid was given, or the boss is dead, or the cast bar was not being shown for the additional time (this includes when the boss is still casting).

##### FAI_StopAllBossesCasting
> * **Description:** Stops all bosses from casting, regardless of the spell that they are casting.
> * **Parameters:** This function has no parameters.
> * **Return values:** This function always returns 1.

##### FAI_StopAllBossesCastingSpell
> * **Description:** Stops all bosses from casting a particular spell.
> * **Parameters:**
>   * `spellid`: The ID of the spell that should stop being cast by all bosses (if they are casting it).
> * **Return values:**
>   * `1`: All bosses stopped casting the given spell.
>   * `0`: An invalid spellid was given.

##### FAI_StopBossCasting
> * **Description:** Stops a boss casting, regardless of the spell that is being cast.
> * **Parameters:**
>   * `bossid`: The ID of the boss that should stop casting (if he is casting).
> * **Return values:**
>   * `1`: If the boss was casting, he stops casting and [FAI_OnBossStopCasting](./Casting-callbacks#fai_onbossstopcasting) is called with `castComplete` false.
>   * `0`: An invalid bossid was given, or an invalid spellid was given.
> * **Note:** If the boss was not casting, FAI_OnBossStopCasting will not be called.

##### FAI_StopBossCastingSpell
> * **Description:** Stops a boss casting a particular spell.
> * **Parameters:**
>   * `bossid`: The ID of the boss that should stop casting (if he is casting).
>   * `spellid`: The ID of the spell that the boss should stop casting.
> * **Return values:**
>   * `1`: If the boss was casting the given spell, he stops casting and [FAI_OnBossStopCasting](./Casting-callbacks#fai_onbossstopcasting) is called with `castComplete` false.
>   * `0`: An invalid bossid was given, or an invalid spellid was given, or the given spell is not the spell that is being cast.
> * **Note:** If the boss was not casting the given spell, FAI_OnBossStopCasting will not be called.

##### FAI_IsBossCasting
> * **Description:** Checks if a boss is casting, regardless of the spell that is being cast.
> * **Parameters:**
>   * `bossid`: The ID of the boss to check.
> * **Return values: (bool)**
>   * `true`: The boss is casting.
>   * `false`: An invalid bossid was given, or an invalid spellid was given, or the boss is not casting.
> * **Note:** When the boss has finished casting, but the cast bar is still shown for the [additional time](./General-defines#fai_cast_bar_show_extra_time), this function will return false! Use [FAI_IsBossCastBarExtra](#fai_isbosscastbarextra) instead.

##### FAI_IsBossCastingSpell
> * **Description:** Checks if a boss is casting a particular spell.
> * **Parameters:**
>   * `bossid`: The ID of the boss to check.
>   * `spellid`: The ID of the spell to check.
> * **Return values: (bool)**
>   * `true`: The boss is casting the given spell.
>   * `false`: An invalid bossid was given, or an invalid spellid was given, or the boss is not casting, or the given spell is not the spell that is being cast.
> * **Note:** When the boss has finished casting, but the cast bar is still shown for the [additional time](./General-defines#fai_cast_bar_show_extra_time), this function will return false! Use [FAI_IsBossCastBarExtraForSpell](#fai_isbosscastbarextraforspell) instead.

##### FAI_IsBossCastBarExtra
> * **Description:** Checks if a boss is showing the cast bar for the [additional time](./General-defines#fai_cast_bar_show_extra_time), regardless of the spell shown.
> * **Parameters:**
>   * `bossid`: The ID of the boss to check.
> * **Return values: (bool)**
>   * `true`: The boss is showing the cast bar for the additional time.
>   * `false`: An invalid bossid was given, or an invalid spellid was given, or the cast bar is not showing for the additional time.
> * **Note:** When the boss is casting, this function will return false! Use [FAI_IsBossCasting](#fai_isbosscasting) instead.

##### FAI_IsBossCastBarExtraForSpell
> * **Description:** Checks if a boss is showing the cast bar for the [additional time](./General-defines#fai_cast_bar_show_extra_time) and the spell shown is a particular spell.
> * **Parameters:**
>   * `bossid`: The ID of the boss to check.
>   * `spellid`: The ID of the spell to check.
> * **Return values: (bool)**
>   * `true`: The boss is showing the cast bar for the additional time and the spell shown is the given spell.
>   * `false`: An invalid bossid was given, or an invalid spellid was given, or the cast bar is not showing for the additional time, or the given spell is not the spell shown.
> * **Note:** When the boss is casting, this function will return false! Use [FAI_IsBossCastingSpell](#fai_isbosscastingspell) instead.