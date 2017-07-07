* New fractions ID's (up to 32). Needs update many data fields because it's contain only 8 elements or 8-bit masks. Maybe rework it as something dynamic
* Video files player. But what to do? Only one/two formats support or take a type/glue/snot and attach huge ffmpeg and have a nice day when compile it for win %(
* Replace all memset() shit. Make init() for all data structures and replace this ugly thing, because it's can't handle things like std::list and other
* Detach display class from bitmap for simplify interfaces
* Make arrays not constant size or easy to configure in something like config.h. For example briefing icons limited by 32 elements( brf_t2 tp2[32]; ).
* Replace memory heap for locale strings with something less hacky
* Replace static render queue with fast dynamic queue for more polygon handle
* Modify ADE structures for handle big textures
* Add support for many image formats (png, jpg)
* Add support for .3ds and may be .x/.obj files
* Add joystick vibration support
* Add multiplayer. Very hard thing, because hard to test. Basic work was done.
* Refactor code: rename structure fields, replace self-writed things with standard (std::list, std::map, ...), integrate methods into classes.
* Try to add palette FX emulation support with shaders. Really, how to do it? Normally we simply shift/replace color for some palette elements, but what to do with full RGB?
