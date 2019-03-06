# Installation Wiki Windows

## Compilation under Windows : 

## Compilation with Visual Studio 2017 Community

Install Tortoise GIT

Install Visual Studio 2017 Community with Visual Studio 2015 Update 3 compiler

Clone GIT into a new folder

Decompress file in libextern/libmng-2.0.3, libextern/jasper and libextern/MediaInfo_DLL_GNU_FromSource Folder

Enter into libextern/libmng-2.0.3 and rename config_win32.h to config.h

Enter into libextern/jasper and copy jasper.vcxproj and jasper.vcxproj.filters into src/libjasper

Enter into Otherlib/libbpg and rename config_win32.h to config.h

Compilation WxWidget

Enter into libextern\wxWidget-master\build\msw\wx_vc15.sln

Compile project in Debug and Release in x64

Compilation Heif-Master

Enter into libextern\heif-master\build and Run cmake_MSVS2017_Win64.bat

Open heif.sln

Change into all project
SDK = > 7.1
Compiler => Visual Studio 2015 Windows XP Compatible

Compile project in Debug and Release in x64

Compilation LibMediaInfo

Into External Librarie, MediaInfo

Change compiler and SDK For MediaInfoLib and Zenlib 
SDK = > 7.1
Compiler => Visual Studio 2015 Windows XP Compatible

Compilation x265

Open x265.sln

Enter into libextern\x265_2.5\build\vc15-x86_64

Run make-solutions.bat

Change project settings : 

SDK = > 7.1
Compiler => Visual Studio 2015 Windows XP Compatible

Compilation RegardsViewer

Open RegardsViewer.sln

Into MediaInfoLib/References Add zlib Project

Delete zlibstat References

Compile Project in Debug and Release Mode

Copy Regards\Resources into x64\Debug
Copy Regards\Resources into x64\Release

Copy all dll libextern\ffmpeg-4.1\bin into x64\Debug and x64\Release

Copy libextern\fftw-3.3.8\lib\ into x64\Debug and x64\Release

Copy libextern\heif_master\lib\heif_shared.dll into x64\Debug and x64\Release

Copy libextern\libjpeg-turbo-1.5.1\bin\x64\turbojpeg.dll into x64\Debug and x64\Release

Copy From AMD APP SDK glut64.dll into into x64\Debug and x64\Release

Copy libextern\x265_2.5\build\vc15-x86_64\Release\libx265.dll into x64\Debug and x64\Release

## **Compilation with GCC and MSYS 2**

## **1 - Install MSYS 2**
Download and MSYS :
http://www.msys2.org/

## **2 - Install Compiler : **
Open MSYS2 Shell and Execute :
pacman -Syuu

## **3 Close the MSYS2 shell once you're asked to And Reopen MSYS2**
Execute :
pacman -Syuu

## **4 - Install Base Developpement Tools :**
pacman -S --needed base-devel mingw-w64-x86_64-toolchain mingw-w64-x86_64-cmake
pacman -S yasm
pacman -S nasm
pacman -S pango-1.0
pacman -S fftw
pacman -S openEXR
pacman -S git
pacman -S autotools

## **5 - Install OpenGL Extension and Lib**
pacman -S freeglut

## **6 - Download and Install CodeLite**
https://codelite.org/

## **7 - Download OpenCL SDK from Amd :**
APP SDK :
https://www.softpedia.com/get/Programming/SDK-DDK/ATI-Stream-SDK.shtml
Install it and remove all OpenGL lib and include

## **8 - Download Regards source code from git :**
https://github.com/jfiguinha/Regards/tree/master

## **9 - Compilation of all libextern**
Go to libextern folder

### Compile exiv2-0.26 : 
Enter into exiv2-0.26 folder
Tape ./configure --enable-video
And make

### Compile ffmpeg-4.1
Enter into ffmpeg-4.1 folder
Tape ./configure --enable-libaom
And make

### Compile heif-master
Enter into heif-master/srcs folder
Tape cmake -G "MSYS Makefiles" ../srcs 
And make

### Compile jasper-1.900.1
Enter into jasper-1.900.1 folder
Tape ./configure
And make

### Compile libde265-master
Enter into libde265-master folder
Tape cmake -G "MSYS Makefiles" ../libde265-master
And make

### Compile libjpeg-turbo-1.5.1
Enter into libjpeg-turbo-1.5.1 folder
Tape ./configure
And make

### Compile libmng-2.0.3
Enter into libmng-2.0.3 folder
Tape ./configure CFLAGS="-I../libjpeg"
And make CFLAGS="-I../libjpeg -DNEED_BOOLEAN"

### Compile libwebp-0.6.0
Enter into libwebp-0.6.0 folder
Tape cmake -G "MSYS Makefiles" ../libwebp-0.6.0
And make

### Compile MediaInfo_DLL_GNU_FromSource
Enter MediaInfo_DLL_GNU_FromSource/MediaInfoLib/Project/GNU Folder
Tape ./configure
And make

### Compile SDL2-2.0.5
Enter into SDL2-2.0.5 folder
Tape ./configure
And make

### Compile wxWidgets-master
Enter into wxWidgets-master folder
./configure --with-libjpeg=builtin --with-libpng=builtin --with-libtiff=builtin --enable-monolithic --enable-unicode --disable-shared --disable-log --disable-debug
And make

### Compile x265_2.5
Enter into x265_2.5/build/msys folder
Tape ./multilib.sh

### Compile libexif
Enter into libexif
Tape ./configure

## **10 - Compilation of Regards**
On the root of the source code Folder, open Regards.wokspace under CodeLite
Compile under RegardsViewer_exe RegardsViewer_Windows Project