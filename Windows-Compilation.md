# Installation Wiki Windows

## Compilation under Windows : 

## Compilation with Visual Studio 2017 Community

### Installation ###

Install Tortoise GIT

Install Visual Studio 2017 Community with Visual Studio 2015 Update 3 compiler

Install msys2

Install cmake for windows

Clone project with git

### Package Installation with vcpkg ###

install vcpkg into libextern folder

git clone https://github.com/Microsoft/vcpkg.git

cd vcpkg

.\bootstrap-vcpkg.bat

cd ..

Run vcpkg.bat

Decompress file libextern/MediaInfo_DLL_GNU_FromSource.tar.gz

copy file under C:\developpement\git\Regards\libextern\tesseract_windows into \libextern\vcpkg\installed\x64-windows\include\tesseract

### Opencv Installation ###

Install cmake from cmake site https://cmake.org/download/

Open CMake gui

Decompress under libextern opencv the two zip file

Choose into cmake the opencv-4.3.0 folder and create a build folder into it.

Click on configure button

Choose Visual Studio 2017 and x64

Change Eigen include folder and src folder

Change OPENCV_EXTRA_MODULES_PATH select opencv\opencv_contrib-4.3.0\modules folder

Click on Generate at the end

Open the solution into the build directory and compile it

### Poppler Installation ###

Decompress poppler_windows-master.zip under libextern

Open CMake gui

Enter into libextern/poppler_windows-master

create new folder build

Click on configure button

Choose Visual Studio 2017 and x64

### Qpdf Installation ###

Decompress qpdf-master.zip under libextern

Open CMake gui

Enter into libextern/qpdf-master

create new folder build

Click on configure button

Choose Visual Studio 2017 and x64

### wxWidget Installation ###

Compilation WxWidget

copy \libextern\wxWidgets-master\src\tiff\libtiff\tiffconf.vc.h to tiffconf.h

Enter into libextern\wxWidget-master\build\msw\wx_vc15.sln

Compile project in Debug and Release in x64

#Crash with clang 

Change :

 #define wxSETUPH_PATH 
        wxCONCAT6(../../../lib/, wxLIB_SUBDIR, /, wxTOOLKIT_PREFIX, wxSUFFIX, /wx/setup.h)

By :

 #define wxSETUPH_PATH ../../../lib/vc_x64_lib/mswu/wx/setup.h

### Heif Installation ###

Compilation Heif-Master

Enter into libextern\heif-master\build and Run cmake_MSVS2017_Win64.bat

Open heif.sln

Change into all project
SDK = > 7.1
Compiler => Visual Studio 2015 Windows XP Compatible

Compile project in Debug and Release in x64

### LibMediaInfo Installation ###

Compilation LibMediaInfo

Into External Librarie, MediaInfo

Change compiler and SDK For MediaInfoLib and Zenlib 
SDK = > 7.1
Compiler => Visual Studio 2015 Windows XP Compatible

Change zlib path into MediaInfoLib ../../../../zLib to ../../../../../zLib

### RegardsViewer Installation ###

Open RegardsViewer.sln

Into MediaInfoLib/References Add zlib Project

Add include folder $(SolutionDir)\libExtern\zlib

Compile Project in Debug and Release Mode

## **Compilation with GCC and MSYS 2**

## **1 - Install MSYS 2 and NSIS**

Download and install MSYS :
http://www.msys2.org/

Download and install NSIS :
https://nsis.sourceforge.io/Main_Page

Download and install NSIS Plugin : 
ZipDLL : 
https://nsis.sourceforge.io/ZipDLL_plug-in


## **2 - Install GIT**

Open msys64
pacman -S git 

## **3 - Clone Source**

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

Under Settings / Environment Variable
ADD PATH 
PATH=C:\msys64\usr\bin;"PATH TO GIT CLONE"/Regards/libextern/wxWidgets-master/include;"PATH TO GIT CLONE"/Regards/libextern/wxWidgets-master/lib/wx/include/msw-unicode-static-3.1;$PATH

Change Settings for compiler 

Include path : 

/mingw64/x86_64-w64-mingw32/include/gdiplus;/mingw64/include/jxrlib;/mingw64/include/SDL2;/mingw64/include/poppler/cpp;/mingw64/include/poppler/;/mingw64/include/eigen3;/mingw64/include/opencv4;$$HOME/ffmpeg_build/include

lib path : 

$$HOME/ffmpeg_build/lib;$$HOME/ffmpeg_build/x64/mingw/lib

Compile under RegardsViewer_exe RegardsViewer_Windows Project

## **8 - Get OpenCL Driver**

AMD SDK APP for OpenCL Driver if you need it 

For Windows :

https://www.softpedia.com/get/Programming/SDK-DDK/ATI-Stream-SDK.shtml