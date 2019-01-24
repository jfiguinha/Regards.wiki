
# Installation Wiki Linux Mint

## **1 - Open a terminal**
Run this command to be up to date
sudo apt-get update
sudo apt-get upgrade

## **2 - Install Compiler and library tools :**

sudo apt-get install gcc

sudo apt-get install g++

sudo apt-get install build-essential

sudo apt-get install cmake

sudo apt-get install binutils-gold

sudo apt-get install yasm

sudo apt-get install nasm

sudo apt install autoconf

sudo apt-get install autotools-dev

sudo apt-get install automake

sudo apt-get install libexif-dev

sudo apt install libgtk-3-dev

sudo apt-get install libpango-1.0

sudo apt-get install libwebkitgtk-3.0-dev

sudo apt-get install freeglut3

sudo apt-get install freeglut3-dev

sudo apt-get install mesa-common-dev

sudo apt-get install git

sudo apt-get install libturbojpeg-dev

sudo apt-get install libSDL2-dev

sudo apt-get install libglew-dev

sudo apt-get install libopenexr-dev

sudo apt-get install libcurl4-openssl-dev

sudo apt-get install libssh-dev

sudo apt-get install libexpat-dev

## **3 - Download and Install CodeLite**
[codelite](https://codelite.org/)

## **4 - Download OpenCL SDK from Amd :**
[AMD APP SDK](https://sourceforge.net/projects/nicehashsgminerv5viptools/files/APP%20SDK%20A%20Complete%20Development%20Platform/)

## **5 - Download Regards from github :**
Source Code :
git clone https://github.com/jfiguinha/Regards/tree/master

## **6 - Compilation of all libextern**
Go to libextern folder

### Compile libaom-master
Enter into libaom-master/libaom folder
Tape cmake path/to/aom
And make
and make install

### Compile exiv2-0.26 : 
Enter into exiv2-0.26 folder
Tape ./configure --enable-video --enable-webready
And make

### Compile fftw-3.3.8 : 
Enter into fftw-3.3.8 folder
Tape ./configure --enable-float
And make

### Compile ffmpeg-4.1
Enter into ffmpeg-4.1 folder
Tape ./configure --enable-libaom
And make

### Compile heif-master
Enter into heif-master folder
Tape cmake ../srcs
make CXX_FLAGS="-std=gnu++11"

### Compile jasper-1.900.1
Enter into jasper-1.900.1 folder
Tape ./configure
And make

### Compile libde265-master
Enter into libde265-master folder
Tape cmake ../libde265-master
And make

### Compile libmng-2.0.3
Enter into libmng-2.0.3 folder
Tape ./configure
And make

### Compile libwebp-0.6.0
Enter into libwebp-0.6.0 folder
Tape cmake ../libwebp-0.6.0
And make

### **Compile MediaInfo_DLL_GNU_FromSource**
Enter MediaInfo_DLL_GNU_FromSource/MediaInfoLib/Project/GNU Folder
Tape ./configure
And make

### **Compile wxWidgets-master**
Enter into wxWidgets-master folder
./configure --with-libjpeg=builtin --with-libpng=builtin --with-libtiff=builtin --enable-monolithic --enable-unicode --disable-shared --disable-log --disable-debug --with-gtk=3
And make

### **Compile x265_2.5**
Enter into x265_2.5/build/linux folder
Tape ./multilib.sh

## **7 - Open Regards Project**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Set gcc as default compiler for MinGW 64 bit Compilers
Change option for this compiler under advanced Panel
Include Path : 
/opt/AMDAPPSDK-3.0/include;/usr/include/OpenEXR;/usr/include/pango-1.0;/usr/include/glib-2.0;/usr/lib/x86_64-linux-gnu/glib-2.0/include;/usr/include/cairo;/usr/include/SDL2;/usr/include/libxml2
Lib Path :
/opt/AMDAPPSDK-3.0/lib

## **8 - Compilation of Regards**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Compile under RegardsViewer_exe RegardsViewer_linux Project