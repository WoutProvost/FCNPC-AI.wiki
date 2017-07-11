[Home](Home) ▸ [Defines](Defines) ▸ **Behaviours**

##### FAI_BOSS_BEHAVIOUR_FRIENDLY
> * **Description:** The boss will never attack, not even when damaged.
> * **Notes:** A target can still be set programmatically with [FAI_SetBossTarget](./Boss-functions#fai_setbosstarget).

##### FAI_BOSS_BEHAVIOUR_NEUTRAL
> * **Description:** A player will [aggro](./Boss-callbacks#fai_onplayergetaggro) an idle boss, if the player damages him from afar, either by using [FAI_DamageBoss](./Boss-functions#fai_damageboss) or by [physically afflicting damage](https://github.com/Open-GTO/FCNPC#callbacks) to the boss.

##### FAI_BOSS_BEHAVIOUR_UNFRIENDLY
> * **Description:** See effects from [FAI_BOSS_BEHAVIOUR_NEUTRAL](#fai_boss_behaviour_neutral). Additionally, a player will [aggro](./Boss-callbacks#fai_onplayergetaggro) an idle boss, if he comes within the boss's [aggroRange](./Boss-functions#fai_getbossaggrorange).