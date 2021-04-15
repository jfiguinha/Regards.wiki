# Installation Wiki Mac OS

## **1 - Install and open Xcode**

## **2 - Install Xcode extension**

## **3 - Install Homebrew**
https://brew.sh/index_fr.html

## **4 - Download Regards and Libextern source code :**
git clone https://github.com/jfiguinha/Regards.git

## **5 - Install and Update package**
Open a Terminal :

Go to the install source folder

Execute ./compilation_macos.sh

## **6 - Compilation of all libextern**
Go to libextern folder

Execute ./compilation_library_macos.sh

## **7 - Download and Install CodeLite**
https://codelite.org/

Open CodeLite

Start Wizard to find C++ compiler

## **8 - Open Regards Project**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Set Gcc as default compiler for MinGW 64 bit Compilers

### For intel mac

In Advanced Panel :

include path:
$$HOME/ffmpeg_build/include;$$HOME/ffmpeg_build/include/opencv4;/usr/local/include;/usr/local/include/sdl2;/usr/local/include/poppler/cpp;/usr/local/opt/jpeg-turbo/include;/usr/local/include/libde265

lib path :
$$HOME/ffmpeg_build/lib;/usr/local/lib;/usr/local/opt/jpeg-turbo/lib

### For Apple Silicon mac

Add "-arch arm64" to clang++ and clang or g++ and gcc command line in tools panel

include path:
/opt/homebrew/include
/opt/homebrew/include/poppler/cpp
/opt/homebrew/include/SDL2
/opt/homebrew/include/openjpeg-2.4
/opt/homebrew/include/libde265
/opt/homebrew/include/opencv4
/opt/homebrew/include/OpenEXR
/opt/homebrew/opt/jpeg-turbo/include

lib path :
/opt/homebrew/lib
/opt/homebrew/opt/jpeg-turbo/lib

### For all system

In template panel Desactivate "Pass the object link to the linker"

## **9 - Compilation of Regards**

Compile under RegardsViewer_exe RegardsViewer_Mac Project