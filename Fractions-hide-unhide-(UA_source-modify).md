With [commit 1](https://github.com/Marisa-Chan/UA_source/commit/669d7a6b4755fec0d51e4dc6e13163025785f6ba) and [commit 2](https://github.com/Marisa-Chan/UA_source/commit/97b5f88142163351620ca0dedaae6c5b8e52af95) all builds after **Apr 7, 2023** have ability to configure hide/unhide factions for the whole "world", level or specific unit.

***

### Do all modifications only in an independent mod dir, do not modify original game!

***

To set hidden factions for the whole "world" modify `world.ini`, in `begin_misc` section parameter `;#!hidden_fractions = factionMask`

Where **factionMask** is combination of faction bits to be hide:

* **2** Resistance
* **4** Sulg
* **8** Myko
* **16** Taer
* **32** BlackSect
* **64** Ghor

So, to hide BlackSect + Ghor:

`;#!hidden_fractions = 96`

 where 96 is 64 + 32, and complete section will be looks like:
```
begin_misc
	one_game_res 	  = no
	shell_default_res = 640_480
	game_default_res  = 640_480
	max_impulse	  = 10000
	beam_energy_start = 500
	beam_energy_add	  = 50
	unit_limit	  = 80
	unit_limit_type	  = 1
	unit_limit_arg	  = 5
	;#!hidden_fractions = 96
end
```


For level file it will be the same thing stored in ``begin_level`` section:

```
begin_level
    set  = 6
    sky  = objects/wow5.base
    slot0        = palette/standard.pal
    slot1        = palette/red.pal
    slot2        = palette/blau.pal
    slot3        = palette/gruen.pal
    slot4        = palette/inverse.pal
    slot5        = palette/invdark.pal
    slot6        = palette/sw.pal
    slot7        = palette/invtuerk.pal
    title_default        = DEBUG
    ;#!hidden_fractions = 96
end
```

***


To hide only one unit a new parameter `;#!hidden` was implemented that can be used in `new_vehicle` or `modify_vehicle` sections and has "**yes/no**" values.

***

Additionally for some special scenarios units also may have `;#!unhide_radar` / `;#!add_unhide_radar` in `new_vehicle` or `modify_vehicle` sections.

This value works the same as `radar` but to **unhide** hidden units and is limited by radar value (it's stupid to "unhide", but do not see it). 

Values are: `0 - disabled`, `[1, radar + 1]`. **1** is same range as `radar = 0` so maximum value is **radar + 1**
