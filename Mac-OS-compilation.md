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

Change link path : 
/usr/local/opt/llvm/bin/clang++ for g++
/usr/local/opt/llvm/bin/clang for gcc

In Advanced Panel :

include path:
$$HOME/ffmpeg_build/include;/usr/local/opt/jpeg/include;/usr/local/opt/cairo/include;/usr/local/opt/glew/include;/usr/local/opt/libpng/include;/usr/local/opt/openexr/include;/usr/local/opt/libexif/include;/usr/local/opt/sane-backends/include;/usr/local/opt/ilmbase/include/OpenEXR;/usr/local/opt/ilmbase/include;/usr/local/opt/libjpeg-turbo/include;/usr/local/opt/webp/include;/usr/local/opt/fftw/include;/usr/local/opt/leptonica/include;/usr/local/opt/tbb/include;/usr/local/opt/jasper/include;/usr/local/opt/libtiff/include;/usr/local/opt/freeimage/include;/usr/local/opt/tesseract/include;/usr/local/opt/qpdf/include;/usr/local/opt/x265/include;/usr/local/opt/SDL2/include/SDL2;/usr/local/opt/poppler/include/poppler/cpp;$$HOME/ffmpeg_build/include/opencv4

lib path :
/usr/local/opt/llvm/lib;/usr/local/opt/openexr/lib;/usr/local/opt/jasper/lib;/usr/local/opt/ilmbase/lib;/usr/local/opt/glib/lib;/usr/local/opt/jpeg/lib;$$HOME/ffmpeg_build/lib;/usr/local/opt/jpeg-turbo/lib;/usr/local/opt/tbb/lib;/usr/local/opt/cairo/lib;/usr/local/opt/libexif/lib;/usr/local/opt/webp/lib;/usr/local/opt/glew/lib;/usr/local/opt/leptonica/lib;/usr/local/opt/tesseract/lib;/usr/local/opt/qpdf/lib;/usr/local/opt/fontconfig/lib;/usr/local/opt/libpng/lib;/usr/local/opt/x265/lib;$$HOME/ffmpeg_build/lib

In template panel Desactivate "Pass the object link to the linker"

## **9 - Compilation of Regards**

Compile under RegardsViewer_exe RegardsViewer_Mac Project