# Download Intel OneAPI

[Intel One API Donwload](https://www.intel.com/content/www/us/en/developer/tools/oneapi/toolkits.html#gs.jyuzlb)

# Installation Wiki Linux Arch

## **1 - Open a terminal**
Run this command to be up to date

Clone Project :

git clone https://github.com/jfiguinha/Regards.git

comment in the opencv_modules.hpp with //#define HAVE_OPENCV_STITCHING

## **2 - Install Compiler and library tools :**

Go to project and execute ./compilation_linux_arch.sh

## 3 - Download and compile CodeLite for Arch

[codelite](https://repo.jkanetwork.com/repo/chaotic-aur/x86_64/)

# Installation Wiki Linux Mint - Ubuntu

## **1 - Open a terminal**
Run this command to be up to date

Clone Project :

git clone https://github.com/jfiguinha/Regards.git

comment in the opencv_modules.hpp with //#define HAVE_OPENCV_STITCHING

## **2 - Install Compiler and library tools :**

Go to project and execute ./compilation_linux.sh

## **3 - Download and Install CodeLite**

[codelite](https://codelite.org/)

# Compilation Wiki 

## **1 - Open Regards Project**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Set gcc as default compiler for intel
Change option for this compiler under advanced Panel

Go to Settings / Build Settings

Choose intel and choose "advanced" tab

Include Path : 

$${HOME}/intel/oneapi/tbb/latest/include
$${HOME}/developpement/git/Regards/libextern/vcpkg-master/installed/x64-linux/include
$${HOME}/developpement/git/Regards/libextern/vcpkg-master/installed/x64-linux/include/poppler
$${HOME}/developpement/git/Regards/libextern/vcpkg-master/installed/x64-linux/include/poppler/cpp
$${HOME}/developpement/git/Regards/libextern/vcpkg-master/installed/x64-linux/include/libde265
$${HOME}/ffmpeg_build/include
/usr/include/pango-1.0
/usr/include/glib-2.0
/usr/lib/glib-2.0/include
/usr/lib/x86_64-linux-gnu/glib-2.0/include
/usr/include/cairo
/usr/include/SDL2
/usr/include
/usr/include/harfbuzz


Lib Path :
$${HOME}/intel/oneapi/tbb/latest/lib/intel64/gcc4.8
$${HOME}/intel/oneapi/compiler/latest/linux/compiler/lib/intel64/
$${HOME}/developpement/git/Regards/libextern/vcpkg-master/installed/x64-linux/lib
$${HOME}/ffmpeg_build/lib
/usr/lib/x86_64-linux-gnu


## **2 - Compilation of Regards**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Compile under RegardsViewer_exe RegardsViewer_linux Project