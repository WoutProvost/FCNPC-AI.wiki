[Home](Home) ▸ [Constants](Constants) ▸ **Critical constants**

Don't try to change the following constants. If you do, you might break the include.

```Pawn
FAI_VERSION                     The current FCNPC-A.I. version.
FAI_INVALID_SPELL_ID            -1
FAI_INVALID_CAST_PROGRESS       -1
FAI_MAX_TEXTDRAWS               8
```

The following constantsare only created when they are not defined somewhere else before. In other words, they are wrapped in `#if !defined` and `#endif`. They are not prefixed with `FAI_` because they are general functions that are used a lot in other scripts.

```Pawn
INVALID_COLOR               -1
INVALID_TIMER_ID            -1
INVALID_ICON_ID             -1
strcpy(%0,%1,%2)            strcat((%0[0] = '\0', %0), %1, %2)
strclr(%0)                  (%0[0] = '\0')
strempty(%1)                ((!(%1[0])) || (((%1[0]) == '\1') && (!(%1[1]))))
```