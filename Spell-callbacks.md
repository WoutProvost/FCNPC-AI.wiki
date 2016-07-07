#####WOW_OnBossStartCasting
>* **Description:** This callback is called when a boss starts casting a spell.
>* **Parameters:** 
>  * `bossid`: The ID of the boss, returned by one of the [WOW_CreateBoss](./Boss-functions#wow_createboss) functions, that is starting to cast.
>  * `spellid`: The ID of the spell, returned by one of the [WOW_CreateSpell](./Spell-functions#wow_createspell) functions, that the boss is starting to cast.
>  * `targetid`: The ID of the player, or INVALID_PLAYER_ID if there is none, that the boss is starting to cast the spell on.
>* **Return values:** This callback does not handle returns.
>* **Notes:**
>  * This callback is only called when TODO[WOW_StartBossCastingSpell](./#wow_startbosscastingspell) is successfully executed.

#####WOW_OnBossStopCasting
>* **Description:** This callback is called when a boss stops casting a spell.
>* **Parameters:** 
>  * `bossid`: The ID of the boss, returned by one of the [WOW_CreateBoss](./Boss-functions#wow_createboss) functions, that is stopping to cast.
>  * `spellid`: The ID of the spell, returned by one of the [WOW_CreateSpell](./Spell-functions#wow_createspell) functions, that the boss is stopping to cast.
>  * `targetid`: The ID of the player, or INVALID_PLAYER_ID if there is none, that the boss is stopping to cast the spell on.
>  * `bool:castComplete`: True if the boss completed the cast, false if not.
>* **Return values:** This callback does not handle returns.