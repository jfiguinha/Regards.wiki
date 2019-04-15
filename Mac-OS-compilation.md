# Installation Wiki Mac OS

## **1 - Install and open Xcode**

## **2 - Install Xcode extension**

## **3 - Install Homebrew**
https://brew.sh/index_fr.html

## **4 - Install and Update package**
Open a Terminal :
brew update
brew upgrade
brew install llvm
brew install pango
brew install git
brew install libexif
brew install OpenEXR

## **5 - Download and Install CodeLite**
https://codelite.org/
Open CodeLite
Start Wizard to find C++ compiler

## **6 - Download Regards and Libextern source code :**
git clone https://github.com/jfiguinha/Regards/tree/master

## **7 - Compilation of all libextern**
Open a Terminal and Go to libextern folder

Decompress file under libextern/libmng-2.0.3, libextern/jasper-1.900.1 and libextern/MediaInfo_DLL_GNU_FromSource

### Compile libaom-master
Create a new folder libaom on libextern folder
Enter into libaom folder
Tape cmake ../libaom-master/aom
And make
and make install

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
Tape cmake ../srcs
And make

### Compile fftw
Enter into fftw-3.3.8 folder
Tape ./configure --enable-float
And make

### Compile jasper-1.900.1
Enter into jasper-1.900.1 folder
Tape ./configure
And make

### Compile libde265-master
Enter into libde265-master folder
Tape cmake ../libde265-master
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
Tape cmake ../libwebp-0.6.0
And make

### Compile MediaInfo_DLL_GNU_FromSource
Enter MediaInfo_DLL_GNU_FromSource/ZenLib/Project/GNU/Library Folder Tape ./configure And make

Enter MediaInfo_DLL_GNU_FromSource/MediaInfoLib/Project/GNU/Library Folder Tape ./configure And make


### Compile SDL2-2.0.5
Enter into SDL2-2.0.5 folder
Tape ./configure
And make

### Compile wxWidgets-master
Enter into wxWidgets-master folder
./configure --with-libjpeg=builtin --with-libpng=builtin --with-libtiff=builtin --enable-monolithic --enable-unicode --disable-shared --disable-log --disable-debug --with-cxx=11
And make

### Compile x265_2.5
Enter into x265_2.5/source folder
Tape cmake ../source
And make

## **8 - Open Regards Project**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Set llvm as default compiler for MinGW 64 bit Compilers
Change option for this compiler under Tools Panel
Add -isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.12.sdk/
for c and c++ compiler tools at the end of the line
In Advanced Panel :
include path:
/usr/local/opt/cairo/include;/usr/local/opt/openexr/include/OpenEXR;/usr/local/opt/ilmbase/include/openexr;/usr/local/opt/libxml2/include/libxml2;/usr/local/opt/curl/include/curl;/usr/local/opt/libexif/include

lib path :
/usr/local/opt/llvm/lib;/usr/local/opt/openexr/lib;/usr/local/opt/ilmbase/lib;/usr/local/opt/glib/lib;/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/usr/lib;/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk/System/Library;/usr/lib/system

## **9 - Compilation of Regards**

Compile under RegardsViewer_exe RegardsViewer_Mac Project