## Installing dependencies

1. Download and install [MSYS2](https://www.msys2.org/)
2. Open `MSYS2 MSYS` terminal window
3. Install packages with `pacman -Sy --disable-download-timeout mingw-w64-i686-gcc make git mingw-w64-i686-openal mingw-w64-i686-SDL2 mingw-w64-i686-SDL2_image mingw-w64-i686-SDL2_net mingw-w64-i686-SDL2_ttf mingw-w64-i686-libvorbis mingw-w64-i686-ffmpeg mingw-w64-i686-lua mingw-w64-i686-cmake`

## Compile

1. Open `MSYS2 MinGW 32-bit` ("C:\msys64\mingw32.exe" if no start menu entry) terminal window and change directory where you want to compile exe.
2. Download sources with `git clone https://github.com/Marisa-Chan/UA_source.git` or extract zip file downloaded by hands
3. `cd UA_source`
4. `cmake -B build -S src`
5. `cmake --build build -j6`
6. Copy `UA_source.exe` from build directory into game directory

## Necessaries dll

1. Open `C:\msys64\mingw32\bin`
2. Copy similar dll's into game directory(and another which run exe will not find):
   * avcodec-58.dll
   * avformat-58.dll
   * avutil-56.dll
   * libaom.dll
   * libbluray-2.dll
   * libbrotlicommon.dll
   * libbrotlidec.dll
   * libbz2-1.dll
   * libcelt0-2.dll
   * libcrypto-1_1.dll
   * libdav1d.dll
   * libffi-7.dll
   * libfreetype-6.dll
   * libgcc_s_dw2-1.dll
   * libglib-2.0-0.dll
   * libgmp-10.dll
   * libgnutls-30.dll
   * libgraphite2.dll
   * libgsm.dll
   * libharfbuzz-0.dll
   * libhogweed-6.dll
   * libiconv-2.dll
   * libidn2-0.dll
   * libintl-8.dll
   * libjpeg-8.dll
   * liblzma-5.dll
   * libmfx-1.dll
   * libmodplug-1.dll
   * libmp3lame-0.dll
   * libnettle-8.dll
   * libogg-0.dll
   * libopenal-1.dll
   * libopencore-amrnb-0.dll
   * libopencore-amrwb-0.dll
   * libopenjp2-7.dll
   * libopus-0.dll
   * libp11-kit-0.dll
   * libpcre16-0.dll
   * libpcre-1.dll
   * libpng16-16.dll
   * librtmp-1.dll
   * libspeex-1.dll
   * libsrt.dll
   * libstdc++-6.dll
   * libtasn1-6.dll
   * libtheoradec-1.dll
   * libtheoraenc-1.dll
   * libtiff-5.dll
   * libunistring-2.dll
   * libvorbis-0.dll
   * libvorbisenc-2.dll
   * libvorbisfile-3.dll
   * libvpx-1.dll
   * libvulkan-1.dll
   * libwavpack-1.dll
   * libwebp-7.dll
   * libwebpmux-3.dll
   * libwinpthread-1.dll
   * libx264-159.dll
   * libx265.dll
   * libxml2-2.dll
   * libzstd.dll
   * lua54.dll
   * SDL2.dll
   * SDL2_image.dll
   * SDL2_net.dll
   * SDL2_ttf.dll
   * swresample-3.dll
   * swscale-5.dll
   * xvidcore.dll
   * zlib1.dll

Next step [[install and run game|Installing game]]

## Updating Sources

1. Open `MSYS2 MinGW 32-bit` terminal window and change directory where you want to compile exe.
2. `cd UA_source/src`
3. `git pull`
4. Delete build dir and repeat build process