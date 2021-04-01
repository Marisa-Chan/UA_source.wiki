## Installing dependencies

1. Download old MSYS2 20160205 with package cache from this [repo](https://github.com/Marisa-Chan/UA_source_XP_build) ([or direct link to zip](https://github.com/Marisa-Chan/UA_source_XP_build/archive/refs/heads/main.zip))
2. Install msys2 by msys2-i686-20160205.exe
3. Copy packages from downloaded `pkg_cache` into Msys2's `/var/cache/pacman/pkg/`. E.g. `C:\msys32\var\cache\pacman\pkg`
4. Open `MSYS2 MSYS` terminal window
5. Important - do not update packages list with `pacman -Sy`
6. Install packages with `pacman -S mingw-w64-i686-gcc make git mingw-w64-i686-openal mingw-w64-i686-SDL2 mingw-w64-i686-SDL2_image mingw-w64-i686-SDL2_net mingw-w64-i686-SDL2_ttf mingw-w64-i686-libvorbis mingw-w64-i686-ffmpeg`
7. Now you need update some packages that has bugs and may result your tank will unable to climb high hill:
8. In MSYS2 window change current directory to where `update/` of downloaded `repo cache` ( E.g. `cd /c/downloaded/repo/update/` )
9. Type `pacman -U mingw-w64-i686-crt-git-5.0.0.4609.566d621-1-any.pkg.tar.xz mingw-w64-i686-openal-1.18.2-1-any.pkg.tar.xz mingw-w64-i686-ffmpeg-2.8.5-2-any.pkg.tar.xz mingw-w64-i686-libvpx-1.5.0-1-any.pkg.tar.xz` and install new package versions.

## Compile

1. Open `MSYS2 MinGW 32-bit` terminal window and change directory where you want to compile exe.
2. Download sources with `git clone https://github.com/Marisa-Chan/UA_source.git` or extract zip file downloaded by hands
3. `cd UA_source/src`
4. `make msys -j 4`
5. Copy `UA_source.exe` into game folder

## Necessaries dll

1. Open `C:\msys32\mingw32\bin`
2. Copy following dll's into game folder:
   * avcodec-56.dll
   * avformat-56.dll
   * avutil-54.dll
   * libbluray-1.dll
   * libbz2-1.dll
   * libdcadec-0.dll
   * libfreetype-6.dll
   * libgcc_s_dw2-1.dll
   * libglib-2.0-0.dll
   * libharfbuzz-0.dll
   * libiconv-2.dll
   * libintl-8.dll
   * libjpeg-8.dll
   * liblzma-5.dll
   * libogg-0.dll
   * libopenal-1.dll
   * libopenjpeg-5.dll
   * liborc-0.4-0.dll
   * libpng16-16.dll
   * libschroedinger-1.0-0.dll
   * libstdc++-6.dll
   * libtiff-5.dll
   * libvorbis-0.dll
   * libvorbisfile-3.dll
   * libwebp-6.dll
   * libwinpthread-1.dll
   * libx264-146.dll
   * libx265.dll
   * SDL2.dll
   * SDL2_image.dll
   * SDL2_net.dll
   * SDL2_ttf.dll
   * swresample-1.dll
   * swscale-3.dll
   * zlib1.dll

Next step [[install and run game|Installing game]]

## Updating Sources

1. Open `MSYS2 MinGW 32-bit` terminal window and change directory where you want to compile exe.
2. `cd UA_source/src`
3. `git pull`
4. Just delete "obj" folder in `UA_source/src/`
5. `make msys -j 4`