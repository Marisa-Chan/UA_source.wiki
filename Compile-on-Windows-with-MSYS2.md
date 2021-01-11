## Installing dependencies

1. Download and install [MSYS2](https://www.msys2.org/)
2. Open `MSYS2 MSYS` terminal window
3. Install packages with `pacman -Sy --disable-download-timeout mingw-w64-i686-gcc make git mingw-w64-i686-openal mingw-w64-i686-SDL2 mingw-w64-i686-SDL2_image mingw-w64-i686-SDL2_net mingw-w64-i686-SDL2_ttf mingw-w64-i686-libvorbis`

## Compile

1. Open `MSYS2 MinGW 32-bit` terminal window and change directory where you want to compile exe.
2. Download sources with `git clone https://github.com/Marisa-Chan/UA_source.git` or extract zip file downloaded by hands
3. `cd UA_source/src`
4. `make msys -j 4`
5. Copy `UA_source.exe` into game folder

## Necessaries dll

1. Open `C:\msys32\mingw32\bin`
2. Copy following dll's into game folder:
   * libbrotlicommon.dll
   * libbrotlidec.dll
   * libbz2-1.dll
   * libdeflate.dll
   * libfreetype-6.dll
   * libgcc_s_dw2-1.dll
   * libglib-2.0-0.dll
   * libgraphite2.dll
   * libharfbuzz-0.dll
   * libiconv-2.dll
   * libintl-8.dll
   * libjpeg-8.dll
   * liblzma-5.dll
   * libogg-0.dll
   * libopenal-1.dll
   * libpcre-1.dll
   * libpng16-16.dll
   * libstdc++-6.dll
   * libtiff-5.dll
   * libvorbis-0.dll
   * libvorbisfile-3.dll
   * libwebp-7.dll
   * libwinpthread-1.dll
   * libzstd.dll
   * SDL2.dll
   * SDL2_image.dll
   * SDL2_net.dll
   * SDL2_ttf.dll
   * zlib1.dll

Next step [[install and run game|Installing game]]

## Updating Sources

1. Open `MSYS2 MinGW 32-bit` terminal window and change directory where you want to compile exe.
2. `cd UA_source/src`
3. `git pull`
4. `make clean`
5. `make msys -j 4`