## Installing dependencies

1. Open terminal
2. `sudo su`
3. `sudo apt install git g++ make cmake ninja libsdl2-dev libsdl2-image-dev libsdl2-ttf-dev libsdl2-net-dev libopenal-dev libvorbis-dev libavcodec-dev libavformat-dev libavutil-dev libswscale-dev libswresample-dev liblua5.3-dev` 


## Compile

1. Open terminal
2. `git clone https://github.com/Marisa-Chan/UA_source.git`
3. `cd UA_source`
4. `cmake -B build -S src`
5. `cmake --build build -j6`


Next step [[install and run game|Installing game]]

## Updating sources

1. Open terminal
2. `cd UA_source/src`
3. `git pull`
4. Delete build dir and repeat compile