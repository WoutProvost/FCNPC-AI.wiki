#####WOW_OnBossEncounterStart
>* **Description:** This callback is called when a player gets aggro from an idle boss.
>* **Parameters:** 
>  * `bossid`: The ID of the boss for which the encounter started.
>  * `reasonShot`: True if the boss was shot from afar, false if the player entered the boss's aggro range.
>  * `firstTarget`: The ID of the player that took aggro from the idle boss.
>* **Return values:** This callback does not handle returns.

#####WOW_OnBossEncounterStop
>* **Description:** This callback is called when no valid players are available for the boss after the encounter started.
>* **Parameters:** 
>  * `bossid`: The ID of the boss for which the encounter started.
>  * `bool:reasonDeath`: True if the encounter stopped because the boss died, false if the encounter stopped because the boss was destroyed, was respawned, .
>  * `lastTarget`: The ID of the player that took aggro from the idle boss.
>* **Return values:** This callback does not handle returns.

WOW_OnPlayerGetAggro(playerid, bossid);
WOW_OnPlayerLoseAggro(playerid, bossid);