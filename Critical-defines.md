Don't try to change these defines. If you do, you might break the include.

	WOW_INVALID_STRING              " "
	WOW_INVALID_COLOR               -1
	WOW_INVALID_TIMER_ID            -1
	WOW_INVALID_BOSS_ID             -1
	WOW_INVALID_ICON_ID             -1
	WOW_INVALID_SPELL_ID            -1
	WOW_INVALID_CAST_PROGRESS       -1
	WOW_MAX_BOSS_TEXTDRAWS          8
	isnull(%1)                      ((!(%1[0])) || (((%1[0]) == '\1') && (!(%1[1]))))
If isnull is already defined in your script, the include will skip the redefine.