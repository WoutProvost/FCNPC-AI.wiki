#####WOW_OnBossStartCasting
>* **Description:** This callback is called when a boss starts casting a spell.
>* **Parameters:** 
>  * `bossid`: The ID of the boss, that was created using one of the [WOW_CreateBoss](./Boss-functions#wow_createboss) functions, that is starting to cast.
>  * `spellid`: The ID of the spell, that was created using one of the [WOW_CreateSpell](./Spell-functions#wow_createspell) functions, that the boss is starting to cast.
>  * `targetid`: The ID of the player that the boss is starting to cast the spell on, or INVALID_PLAYER_ID if there is none.
>* **Return values:** This callback does not handle returns.