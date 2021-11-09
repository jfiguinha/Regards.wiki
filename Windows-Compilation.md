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

