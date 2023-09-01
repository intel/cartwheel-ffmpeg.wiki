## Prerequisites
* Microsoft Visual Studio with “Desktop development with C++” VS2019 is going to be used in this doc
* [MSYS2](http://msys2.github.io/)(GNU Make environment)
* [YASM](http://yasm.tortall.net/)(x86 assembly code compiler)

## Mingw64 Setup
* Download the latest MSYS2 installer from http://msys2.github.io/
* In C:\msys64\msys2_shell.cmd, edit rem set MSYS2_PATH_TYPE=inherit to set MSYS2_PATH_TYPE=inherit (remove rem)
* Launch Visual Studio x64 Native Tools Command Prompt for VS 2019 from start menu 
* Run following command from the command prompt above (use the correct drive and location of your MSYS2 installation)  

  $C:\msys64\msys2_shell.cmd -mingw64  

* Now you have mingw64 window open, next get the latest packages  

  $pacman -S make gcc pkg-config perl diffutils git  

* Rename or remove link.exe in the MSYS2 usr bin folder (E.g. C:\msys64\usr\bin\link.exe) to prevent conflict with MSVC link.exe
* Download YASM executable from http://yasm.tortall.net/Download.html. You have to download the "general use" binaries and NOT the ones for VS2010. The last tested version was yasm-1.3.0-win64.exe.
* Rename the downloaded executable to yasm.exe and place it in your MSYS2 path. E.g.C:\msys64\usr\bin\yasm.exe

## Verify your Environment Setup
* In the Mingw64 shell verify that all the tools below are setup properly by running the following commands  

  $ which cl  

    /c/Program Files (x86)/Microsoft Visual Studio/2019/Community/VC/Tools/MSVC/14.29.30037/bin/HostX86/x64/cl  

  $ which link  

    /c/Program Files (x86)/Microsoft Visual Studio/2019/Community/VC/Tools/MSVC/14.29.30037/bin/HostX86/x64/link  

  $ which yasm  

  /usr/bin/yasm  

Verify that the tools are in the path and point to the right location where MSYS2 and Visual Studio are installed  

## oneVPL build instruction
* If you don’t have oneVPL dispatcher, you will need to build it manually  

  $ git clone https://github.com/oneapi-src/oneVPL.git  

  $ cd oneVPL  

  $ mkdir build  

  $ cd build  

  $ cmake ..  

* Open vpl.sln using Visual Studio in your build file.
* Choose Release build at the top. Then find vpl solution and right click to build. 
* After build finishes, you will get vpl.lib and libvpl.dll in oneVPL/build/Release
* Find vpl.pc in oneVPL/build/dispatcher/pkgconfig
* Modify vpl.pc using absolute path. Make sure compiler can find vpl.lib in libdir and headers in includedir. For example  

  libdir=C:/msys64/home/username/oneVPL/build/Release  

  includedir=C:/msys64/home/username/oneVPL/api/vpl  

  Note: Following file path cannot be recognized by mingw64  

  libdir=C:\msys64\home\username\oneVPL\build\Release  

## Cartwheel-FFmpeg build instruction with oneVPL enabled
* Open MSYS2 Shell from the command prompt above 
  C:\msys64\msys2_shell.cmd -mingw64  

* In mingw64 environment  

  $ echo $PKG_CONFIG_PATH  

* Move vpl.pc under PKG_CONFIG_PATH to make pkg-config find it.
* In your mingw64 shell navigate to your cloned FFmpeg folder. E.g.  

  $ cd ffmpeg  

* where to get and apply patches [git clone and apply patches](https://github.com/intel/cartwheel-ffmpeg/blob/master/README.cartwheel)
* how to build cartwheel ffmpeg  

  $ ./configure --enable-libvpl && make  

* to run ffmpeg in you currently build folder
* When you run ffmpeg.exe, you will need to copy libvpl.dll under the same path or under system environment variable path.


