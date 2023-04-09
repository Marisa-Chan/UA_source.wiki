With [commit 1](https://github.com/Marisa-Chan/UA_source/commit/669d7a6b4755fec0d51e4dc6e13163025785f6ba) and [commit 2](https://github.com/Marisa-Chan/UA_source/commit/97b5f88142163351620ca0dedaae6c5b8e52af95) all builds after **Apr 7, 2023** will have ability to configure hide/unhide fractions for whole "world", level or just unit.

***

### Do all modifies only in independent mod dir, do not modify original game!

***

For set hidden fractions for whole "world" add into `world.ini`, into `begin_misc` section parameter `;#!hidden_fractions = fractionMask`

Where's **fractionMask** is combination of fraction bits to be hide:

* **2** Resistance
* **4** Sulg
* **8** Myko
* **16** Taer
* **32** BlackSect
* **64** Ghor

So, to hide BlackSect + Ghor 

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


For level file it will be same thing stored in ``begin_level`` section:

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


To hide only one unit implemented new parameter `;#!hidden` that's can be stored into `new_vehicle` or `modify_vehicle` sections and has "**yes/no**" values.

***

Additionally for some special scenarios units also may have `;#!unhide_radar` / `;#!add_unhide_radar` for `new_vehicle` or `modify_vehicle` sections.

This value works the same as `radar` but for **unhide** hidden units and limited by radar value(it's stupid to "unhide", but do not see it). 

Values is: `0 - disabled`, `[1, radar + 1]`. **1** is same range as `radar = 0` so maximum value is **radar + 1**
