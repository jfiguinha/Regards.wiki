
# Installation Wiki Linux Mint

## **1 - Open a terminal**
Run this command to be up to date

Clone Project :

git clone https://github.com/jfiguinha/Regards.git

## **2 - Install Compiler and library tools :**

Go to project and execute ./compilation_linux.sh

## **3 - Download and Install CodeLite**

[codelite](https://codelite.org/)

## **4 - Download and Install AMD SDK**

[AMD APP SDK](https://sourceforge.net/projects/nicehashsgminerv5viptools/files/APP%20SDK%20A%20Complete%20Development%20Platform/)

## **5 - Open Regards Project**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Set gcc as default compiler for MinGW 64 bit Compilers
Change option for this compiler under advanced Panel

Include Path : 

/usr/include/OpenEXR;/usr/include/pango-1.0;/usr/include/glib-2.0;/usr/lib/x86_64-linux-gnu/glib-2.0/include;/usr/include/cairo;/usr/include/SDL2;/usr/include/libxml2;/opt/AMDAPPSDK-3.0/include

Lib Path : 

/opt/AMDAPPSDK-3.0/lib/x86_64/sdk

## **6 - Compilation of Regards**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Compile under RegardsViewer_exe RegardsViewer_linux Project