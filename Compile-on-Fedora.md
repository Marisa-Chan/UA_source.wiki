## Installing dependencies

1. Open terminal
2. `sudo dnf install git gcc-c++ make cmake ninja-build pkgconf-pkg-config SDL2-devel SDL2_image-devel SDL2_ttf-devel SDL2_net-devel openal-soft-devel libvorbis-devel mesa-libGL-devel ffmpeg-free-devel lua-devel` 


## Compile

1. Open terminal
2. `git clone https://github.com/Marisa-Chan/UA_source.git`
3. `cd UA_source`
4. `cmake -B build -S src`
5. `cmake --build build -j"$(nproc)"`


Next step [[install and run game|Installing game]]

## Updating sources

1. Open terminal
2. `cd UA_source/src`
3. `git pull`
4. Delete build dir and repeat compile