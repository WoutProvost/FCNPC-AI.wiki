[Home](Home) ▸ [Callbacks](Callbacks) ▸ **Casting callbacks**

##### <a name="fai_onbossstartcasting">FAI_OnBossStartCasting`(bossid, spellid, targetid)`</a>
> * **Description:** This callback is called when a boss starts casting a spell.
> * **Parameters:**
>   * `bossid`: The ID of the boss that is starting to cast.
>   * `spellid`: The ID of the spell that the boss is starting to cast.
>   * `targetid`: The ID of the player, or INVALID_PLAYER_ID if there is none, that the boss is starting to cast the spell on.
> * **Return values:** This callback does not handle returns.
> * **Notes:**
>   * This callback is only called when [FAI_StartBossCastingSpell](./Casting-functions#fai_startbosscastingspell) is successfully executed. It is not called when it was not successfully executed.

##### <a name="fai_onbossstopcasting">FAI_OnBossStopCasting`(bossid, spellid, targetid, bool:castComplete)`</a>
> * **Description:** This callback is called when a boss stops casting a spell. If [FAI_OnBossEncounterStop](./Boss-callbacks#fai_onbossencounterstop) is called, this callback is called as well.
> * **Parameters:**
>   * `bossid`: The ID of the boss that is stopping to cast.
>   * `spellid`: The ID of the spell that the boss is stopping to cast.
>   * `targetid`: The ID of the player, or INVALID_PLAYER_ID if there is none, that the boss is stopping to cast the spell on.
>   * `bool:castComplete`: True if the boss completed the cast, false if not.
> * **Return values:** This callback does not handle returns.