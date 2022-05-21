# Installation Wiki Windows

## Compilation under Windows : 

## Compilation with Visual Studio 2022 Community and Intel One API

### Installation ###

Install Visual Studio 2022 Community

https://visualstudio.microsoft.com/downloads/

CMake for windows : 

https://cmake.org/download/

Install Intel OneAPI

https://software.intel.com/content/www/us/en/develop/tools/oneapi/base-toolkit/download.html

Windows 10 SDK 10.0.17663

https://go.microsoft.com/fwlink/p/?LinkID=2033908

### Package Installation with vcpkg ###

install vcpkg into libextern folder

git clone https://github.com/Microsoft/vcpkg.git

cd vcpkg

.\bootstrap-vcpkg.bat

Copy file vcpkg.bat into vcpkg folder

Run vcpkg.bat

### ffmpeg Installation ###

Decompress ffmpeg-master.zip under libextern folder

### Heif Installation ###

Compilation Heif-Master

Enter into libextern\heif-master\build and Run cmake_MSVS2022_Win64.bat

Open heif.sln

Compile project in Debug and Release in x64

### Comment include line ###

Need to comment #include <winsock2.h>

file : vcpkg/installed/x64-windows/include/libraw/libraw_datastream.h

file : vcpkg/installed/x64-windows/include/tesseract/ocrclass.h

Need to comment in Tesseract file : tesscallback.h

`// Specified by TR1 [4.7.2] Reference modifications.`
`template <class T>`
`struct remove_reference;`
`template <typename T>`
`struct remove_reference {`
  `using type = T;`
`};`
`template <typename T>`
`struct remove_reference<T&> {`
  `using type = T;`
`};`

### RegardsViewer Installation ###

Open RegardsViewer.sln

Compile Project in Debug and Release Mode

