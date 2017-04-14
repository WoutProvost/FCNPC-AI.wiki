[Home](Home) ▸ [Defines](Defines) ▸ **Critical defines**

Don't try to change these defines. If you do, you might break the include.

	FAI_VERSION                     The current FCNPC A.I. version.
	FAI_INVALID_STRING              " "
	FAI_INVALID_COLOR               -1
	FAI_INVALID_TIMER_ID            -1
	FAI_INVALID_BOSS_ID             -1
	FAI_INVALID_ICON_ID             -1
	FAI_INVALID_SPELL_ID            -1
	FAI_SPELL_TYPE_INVALID          -1
	FAI_PERCENT_TYPE_INVALID        -1
	FAI_INVALID_CAST_PROGRESS       -1
	FAI_MAX_BOSS_TEXTDRAWS          8
	FAI_isnull(%1)                  ((!(%1[0])) || (((%1[0]) == '\1') && (!(%1[1]))))