## Installing dependencies

1. Open terminal
2. `su`
3. `pacman -S gcc cmake ninja make git sdl2 sdl2_image sdl2_ttf sdl2_net openal libvorbis ffmpeg lua53`


## Compile

1. Open terminal
2. `git clone https://github.com/Marisa-Chan/UA_source.git`
3. `cd UA_source`
4. `cmake -B build -S src`
5. `cmake --build build -j6`

Next step [[install and run game|Installing game]]

## Updating Sources
1. Open terminal
2. `cd UA_source/src`
3. `git pull`
4. Delete build dir and repeat compile