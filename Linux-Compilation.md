# Installation Wiki Linux Arch

## **1 - Open a terminal**
Run this command to be up to date

Clone Project :

git clone https://github.com/jfiguinha/Regards.git

comment in the opencv_modules.hpp with //#define HAVE_OPENCV_STITCHING

## **2 - Install Compiler and library tools :**

Go to project and execute ./compilation_linux_arch.sh

The program will be compiled under RegardsViewer_linux\Release folder

If you want debug it you can proceed with the installation of Codelite

## 3 - Download and compile CodeLite for Arch

[codelite](https://tutorialforlinux.com/2019/09/30/how-to-install-codelite-on-arch-gnu-linux/)

## **4 - Get OpenCL Driver**

AMD SDK APP for OpenCL Driver if you need it 

For Linux :

https://sourceforge.net/projects/nicehashsgminerv5viptools/files/APP%20SDK%20A%20Complete%20Development%20Platform/

## **5 - Open Regards Project**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Set gcc as default compiler for MinGW 64 bit Compilers
Change option for this compiler under advanced Panel

Go to Settings / Build Settings

Choose MinGW 64bit and choose "advanced" tab

Add -fopenmp to g++ compiler path

Include Path : 

$${HOME}/developpement/git/Regards/libextern/vcpkg-master/installed/x64-linux/include<br>
$${HOME}/developpement/git/Regards/libextern/vcpkg-master/installed/x64-linux/include/poppler<br>
$${HOME}/developpement/git/Regards/libextern/vcpkg-master/installed/x64-linux/include/poppler/cpp<br>
$${HOME}/developpement/git/Regards/libextern/vcpkg-master/installed/x64-linux/include/libde265<br>
$${HOME}/developpement/git/Regards/libextern/opencv/opencv-4.5.1/3rdparty/openexr/Half<br>
$${HOME}/developpement/git/Regards/libextern/opencv/opencv-4.5.1/3rdparty/openexr/Iex<br>
$${HOME}/developpement/git/Regards/libextern/opencv/opencv-4.5.1/3rdparty/openexr/IlmImf<br>
$${HOME}/developpement/git/Regards/libextern/opencv/opencv-4.5.1/3rdparty/openexr/IlmThread<br>
$${HOME}/developpement/git/Regards/libextern/opencv/opencv-4.5.1/3rdparty/openexr/Imath<br>
$${HOME}/developpement/git/Regards/libextern/opencv/opencv-4.5.1/build/3rdparty/tiff<br>
$${HOME}/developpement/git/Regards/libextern/opencv/opencv-4.5.1/build/3rdparty/openexr<br>
$${HOME}/developpement/git/Regards/libextern/wxWidgets-master/src/tiff/libtiff<br>
$${HOME}/ffmpeg_build/include/opencv4<br>
$${HOME}/ffmpeg_build/include/openjpeg-2.4<br>
$${HOME}/ffmpeg_build/include/poppler/cpp<br>
$${HOME}/ffmpeg_build/include/poppler<br>
$${HOME}/ffmpeg_build/include<br>
/usr/include/pango-1.0<br>
/usr/include/poppler/cpp<br>
/usr/include/poppler<br>
/usr/include/glib-2.0<br>
/usr/lib/glib-2.0/include<br>
/usr/lib/x86_64-linux-gnu/glib-2.0/include<br>
/usr/include/cairo<br>
/usr/include/SDL2<br>
/usr/include<br>
/usr/include/harfbuzz<br>



Lib Path :
$${HOME}/developpement/git/Regards/libextern/opencv/opencv-4.5.1/build/3rdparty/lib<br>
$${HOME}/developpement/git/Regards/libextern/vcpkg-master/installed/x64-linux/lib<br>
$${HOME}/ffmpeg_build/lib<br>
/usr/lib/x86_64-linux-gn<br>

## **6 - Compilation of Regards**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Compile under RegardsViewer_exe RegardsViewer_linux Project

# Installation Wiki Linux Mint - Ubuntu

## **1 - Open a terminal**
Run this command to be up to date

Clone Project :

git clone https://github.com/jfiguinha/Regards.git

comment in the opencv_modules.hpp with //#define HAVE_OPENCV_STITCHING

## **2 - Install Compiler and library tools :**

Go to project and execute ./compilation_linux.sh

The program will be compiled under RegardsViewer_linux\Release folder

If you want debug it you can proceed with the installation of Codelite

## **3 - Download and Install CodeLite**

[codelite](https://codelite.org/)

## **4 - Get OpenCL Driver**

AMD SDK APP for OpenCL Driver if you need it 

For Linux :

https://sourceforge.net/projects/nicehashsgminerv5viptools/files/APP%20SDK%20A%20Complete%20Development%20Platform/

## **5 - Open Regards Project**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Set gcc as default compiler for MinGW 64 bit Compilers
Change option for this compiler under advanced Panel

Go to Settings / Build Settings

Choose MinGW 64bit and choose "advanced" tab

add -fopenmp to g++ compiler

Include Path : 

/usr/include/pango-1.0;/usr/include/aom;/usr/include/glib-2.0;/usr/include/poppler/cpp;/usr/lib/x86_64-linux-gnu/glib-2.0/include;/usr/lib/glib-2.0/include;/usr/include/cairo;/usr/include/SDL2;/usr/include/jxrlib;/usr/include/harfbuzz;$${HOME}/ffmpeg_build/include/;$${HOME}/ffmpeg_build/include/poppler;$${HOME}/ffmpeg_build/include/poppler/cpp;$${HOME}/ffmpeg_build/include/opencv4

Lib Path :
$${HOME}/ffmpeg_build/lib

## **6 - Compilation of Regards**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Compile under RegardsViewer_exe RegardsViewer_linux Project