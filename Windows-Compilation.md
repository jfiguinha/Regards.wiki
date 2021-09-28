# Installation Wiki Windows

## Compilation under Windows : 

## Compilation with Visual Studio 2019 Community and Intel One API

### Installation ###

Install Visual Studio 2019 Community

https://visualstudio.microsoft.com/downloads/

Install Intel OneAPI

https://software.intel.com/content/www/us/en/develop/tools/oneapi/base-toolkit/download.html

### Package Installation with vcpkg ###

install vcpkg into libextern folder

git clone https://github.com/Microsoft/vcpkg.git

cd vcpkg

.\bootstrap-vcpkg.bat

cd ..

Run vcpkg.bat

copy file under C:\developpement\git\Regards\libextern\tesseract_windows into \libextern\vcpkg\installed\x64-windows\include\tesseract

### Opencv Installation ###

Install cmake from cmake site https://cmake.org/download/

Open CMake gui

Decompress under libextern opencv the two zip file

Choose into cmake the opencv-4.5.1 folder and create a build folder into it.

Click on configure button

Choose Visual Studio 2019 and x64

Change Eigen include folder and src folder

Change OPENCV_EXTRA_MODULES_PATH select opencv\opencv_contrib-4.3.0\modules folder

Click on Generate at the end

Open the solution into the build directory and compile it

### wxWidget Installation ###

Compilation WxWidget

copy \libextern\wxWidgets-master\src\tiff\libtiff\tiffconf.vc.h to tiffconf.h

Enter into libextern\wxWidget-master\build\msw\wx_vc16.sln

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

### RegardsViewer Installation ###

Open RegardsViewer.sln

Compile Project in Debug and Release Mode

