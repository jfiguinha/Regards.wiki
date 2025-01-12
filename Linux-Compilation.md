# Installation Wiki Linux Arch

## **1 - Open a terminal**
Run this command to be up to date

Clone Project :

git clone https://github.com/jfiguinha/Regards.git

comment in the opencv_modules.hpp with //#define HAVE_OPENCV_STITCHING

## 3 - Download and compile CodeLite for Arch

[codelite](https://repo.jkanetwork.com/repo/chaotic-aur/x86_64/)

# Installation Wiki Linux Mint - Ubuntu 22 or linux mint 21

## **1 - Open a terminal**
Run this command to be up to date

Clone Project :

git clone https://github.com/jfiguinha/Regards.git

comment in the opencv_modules.hpp with //#define HAVE_OPENCV_STITCHING

Download the cuda missing dll for compilation
[Cuda dll](https://github.com/jfiguinha/RegardsModel/releases/download/v1.0/cuda_dll.tar.gz)

Decompress under cuda_dll folder under libextern

## **2 - Install Compiler and library tools :**

Go to project and execute ./compilation_linux.sh

## **3 - Download and Install CodeLite**

[codelite](https://codelite.org/)

# Cuda Installation wiki

First apply quick start guide : 

[Quick Nvidia Install](https://docs.nvidia.com/cuda/cuda-quick-start-guide/index.html)

Install Toolkit and DNN : 

Download and install this file for ubuntu 22 : 

`cuda-repo-ubuntu2204-12-6-local_12.6.3-560.35.05-1_amd64.deb`<br>
`cuda-keyring_1.1-1_all.deb`<br>
`cudnn-local-repo-cross-sbsa-ubuntu2204-8.9.7.29_1.0-1_all.deb`<br>

[Cuda Installation](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html#ubuntu)

`sudo dpkg -i cuda-keyring_1.1-1_all.deb`<br>
`sudo apt install gcc-10`<br>
`sudo apt install nvidia-cuda-toolkit`<br>
`sudo apt install libcudnn8`<br>
`sudo apt install libcudnn8-dev`<br>
`sudo apt install libcudnn8-samples`<br>

# Compilation Wiki 

## **1 - Open Regards Project**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Set gcc as default compiler for intel
Change option for this compiler under advanced Panel


Go to Settings / Build Settings

Choose intel and choose "advanced" tab

Include Path : 

`$${HOME}/developpement/git/Regards/libextern/oneapi-tbb-2022.0.0/include`
`$${HOME}/developpement/git/Regards/libextern/vcpkg/installed/x64-linux/include/Imath`
`$${HOME}/developpement/git/Regards/libextern/vcpkg/installed/x64-linux/include/libde265`
`$${HOME}/developpement/git/Regards/libextern/vcpkg/installed/x64-linux/include/poppler`
`$${HOME}/developpement/git/Regards/libextern/vcpkg/installed/x64-linux/include/poppler/cpp`
`$${HOME}/developpement/git/Regards/libextern/vcpkg/installed/x64-linux/include`
`$${HOME}/ffmpeg_build/include`
`/usr/include/pango-1.0`
`/usr/local/cuda/include`
`/usr/include/glib-2.0`
`/usr/lib/glib-2.0/include`
`/usr/lib/x86_64-linux-gnu/glib-2.0/include`
`/usr/include/cairo`
`/usr/include/SDL2`
`/usr/include`
`/usr/include/harfbuzz`

Lib Path :<br>
`$${HOME}/developpement/git/Regards/libextern/oneapi-tbb-2022.0.0/lib/intel64/gcc4.8`
`$${HOME}/developpement/git/Regards/libextern/vcpkg/installed/x64-linux/lib`
`$${HOME}/developpement/git/Regards/libextern/vcpkg/installed/x64-linux/lib/manual-link/opencv4_thirdparty`
`$${HOME}/ffmpeg_build/lib`
`/usr/local/cuda/lib64`
`/usr/lib/x86_64-linux-gnu`

Do the same for cuda compiler<br>
Add in Templates tab : New file template for cu<br>

File Extension : cu<br>
Type : Source<br>
Pattern : `/usr/local/cuda/bin/nvcc -std=c++14 $(SourceSwitch) "$(FileFullPath)" $(ObjectSwitch)$(IntermediateDirectory)/$(ObjectName)$(ObjectSuffix) $(IncludePath)`<br>

## **2 - Compilation of Regards**

On the root of the source code Folder, open Regards.wokspace under CodeLite
Compile under RegardsViewer_exe RegardsViewer_linux Project