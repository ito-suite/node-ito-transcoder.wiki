This module is licensed under the Gnu Public License Version 3. 

It includes literally dozens of third-party programmes, and this page is a work in progress that seeks to track these programmes and licenses. The following is a list of all software installed by the `build.sh` script.

### Installed from apt-get
```
System Dependencies
  autoconf automake build-essential checkinstall pkg-config git mercurial
  chrpath git-core libperl-dev libperl5.14 bash-completion libssl-dev xdg-utils libtool detox

AV Dependencies
  libgpac-dev libjack-jackd2-dev libmp3lame-dev libopencore-amrnb-dev libopencore-amrwb-dev 
  librtmp-dev libtheora-dev libvorbis-dev libflac-dev flac 
  texi2html zlib1g-dev libass-dev libsdl1.2-dev frei0r-plugins-dev nasm 
  libasound2-plugins libasound2-python libsox1b libsox-fmt-all libsox-fmt-ffmpeg sox libxvidcore-dev 
  atool mplayer gstreamer 
  mediainfo

Image Dependencies
  icc-profiles 
  libexif12 libexif-dev libimage-exiftool-perl
  libtiff-dev libtiff5 libtiff5-dev libtiff-tools 
  libjpeg-dev libjpeg8 libjpeg8-dbg libjpeg62 libjpeg62-dev libjpeg-progs 
  libpng-dev libgif-dev pngcrush libpng12-0 libpng12-dev libpng++-dev libpng3 libpnglite-dev pngtools 
  liblcms1-dev  libexiv2-dev zlib1g-dev libbz2-dev netpbm 
  liblensfun-dev ufraw dcraw 
  zlib1g-dbg zlib1g zlib1g-dev 
  libavcodec-dev libavformat-dev libswscale-dev openexr libopenexr6 libopenexr-dev
  qrencode opencv

Compression Dependencies
  p7zip rar unrar lzip bzip2 file unzip zip

Document Dependencies
  ghostscript  python-cairo python-gi-cairo pdftohtml  poppler-utils pdf2svg libfontconfig1-dev \
  libreoffice asciidoc

3D Dependencies
   meshlab xvfb

```

### Built from Source
```
jsawk
CMake
yasm
unoconv
ufraw
x264
x265
fdk-aac
lame
opus
libvpx
ffmpeg  -> ./configure --prefix="/usr/local" --extra-cflags="-I/usr/local/include" --extra-ldflags="-L/usr/local/lib" --extra-libs="-ldl" --enable-gpl --enable-nonfree --enable-fontconfig --enable-frei0r  --enable-libass --enable-libfdk-aac --enable-libfaac --enable-libmp3lame --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libopus --enable-libtheora --enable-libvorbis  --enable-libvpx --enable-libxvid --enable-libx264 --enable-libx265 --enable-version3
qt-faststart
clamav
lcms
zlib
libwebp
jasper (jpeg2000)
GraphicsMagick
three.js
py-stl
meshconv
Xvfb
libpng16
pngquant
phantomjs


