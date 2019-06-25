[Home](Home) ▸ [Constants](Constants) ▸ **Behaviours**

##### FAI__BEHAVIOUR_FRIENDLY
> * **Description:** The NPC will never attack, not even when damaged.
> * **Notes:** A target can still be set programmatically with [FAI_SetTarget](./NPC-functions#fai_settarget).
***

##### FAI__BEHAVIOUR_NEUTRAL
> * **Description:** A player will [aggro](./NPC-callbacks#fai_onplayergetaggro) an idle NPC, if the player damages him from afar, either by using [FAI_Damage](./NPC-functions#fai_damage) or by [physically afflicting damage](https://github.com/Open-GTO/FCNPC#callbacks) to the NPC. If the NPC's target becomes [invalid](./NPC-functions#fai_isvalidforplayer), he will try to find a new valid target within his [aggroRange](./NPC-functions#fai_getaggrorange). If there are multiple players in his aggro range, the closest player will be chosen. If he doesn't find a player, the encounter [stops](./NPC-callbacks#fai_onencounterstop).
***

##### FAI__BEHAVIOUR_UNFRIENDLY
> * **Description:** See effects from [FAI_BEHAVIOUR_NEUTRAL](#fai_behaviour_neutral). Additionally, a player will [aggro](./NPC-callbacks#fai_onplayergetaggro) an idle NPC, if he comes within the NPC's [aggroRange](./NPC-functions#fai_getaggrorange).