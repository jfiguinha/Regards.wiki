# Installation Wiki Windows

## Compilation under Windows : 

## Compilation with Visual Studio 2017 Community

Install Tortoise GIT

Install Visual Studio 2017 Community with Visual Studio 2015 Update 3 compiler

Clone project

install vcpkg into libextern folder

Readme file : https://github.com/Microsoft/vcpkg/blob/master/README.md

git clone https://github.com/Microsoft/vcpkg.git

cd vcpkg

.\bootstrap-vcpkg.bat

vcpkg install tesseract:x64-windows --recurse

vcpkg install freeimage:x64-windows --recurse

vcpkg install fftw3:x64-windows --recurse

vcpkg install cairo:x64-windows --recurse

vcpkg install libxml2:x64-windows --recurse

vcpkg install libexif:x64-windows --recurse

vcpkg install ffmpeg:x64-windows --recurse

Decompress file  libextern/jasper and libextern/MediaInfo_DLL_GNU_FromSource Folder

Enter into libextern/jasper and copy jasper.vcxproj and jasper.vcxproj.filters into src/libjasper

Enter into Otherlib/libbpg and rename config_win32.h to config.h

Compilation poppler

Enter into libextern/poppler_windows-master

create new folder build

Enter into this folder

cmake -G "Visual Studio 15 2017" -A x64 ../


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

## **2 - Install GIT**

Open msys64
pacman -S git 

## **3 Clone Source**

git clone https://github.com/jfiguinha/Regards.git

## **4 - Install Base Developpement Tools :**

go to the source code folder
execute compilation_windows.sh

## **5 - Compilation of all libextern**
Go to libextern folder

Execute compilation_library_window.sh

## **6 - Download and Install CodeLite**

https://codelite.org/

## **7 - Compilation of Regards**
On the root of the source code Folder, open Regards.wokspace under CodeLite

Change Settings for compiler 

Include path : /mingw64/include/OpenEXR

Compile under RegardsViewer_exe RegardsViewer_Windows Project

## **8 - Get OpenCL Driver**

AMD SDK APP for OpenCL Driver if you need it 

For Windows :

https://www.softpedia.com/get/Programming/SDK-DDK/ATI-Stream-SDK.shtml