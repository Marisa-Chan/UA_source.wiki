## Installing dependencies

1. Download and install [MSYS2](https://www.msys2.org/)
2. Open msys terminal window
3. Install packages with `pacman -Sy --disable-download-timeout mingw-w64-x86_64-gcc make git mingw-w64-x86_64-openal mingw-w64-x86_64-SDL2 mingw-w64-x86_64-SDL2_image mingw-w64-x86_64-SDL2_net mingw-w64-x86_64-SDL2_ttf mingw-w64-x86_64-libvorbis`

## Compile

1. Open msys terminal window
2. Download sources with `git clone https://github.com/Marisa-Chan/UA_source.git` or extract zip file downloaded by hands
3. `cd UA_source/src`
4. `make win32`


Next step [[install and run game|Installing game]]