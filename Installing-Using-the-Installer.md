Prerequisite- one installer made from the build.iss file using Innosetup.

Run the installer. Once complete, it will probably have an error relating to some missing DLL's. To get them, install [MinGW-W64](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download), version 7.3.0, with posix threads and seh exceptions handling. Make sure there aren't any other versions of MinGW installed. Then copy the missing DLL's from the mingw-w64 installation into the place where cymapper is installed. The mingw-w64 DLL's should be in somewhere like C:\Program Files\mingw-w64\x86_64-7.3.0-posix-seh-rt_v6-rev0\mingw64\bin. Cymapper should be installed somewhere like C:\Program Files (x86)\Cymapper.

Once the DLL's are copied it should work. DLL's that have been [missing in the past](https://trello.com/c/d5JPuCyi/25-installer-missing-dlls) are:

* libgcc_s_seh-1.dll
* libstdc++-6.dll
* libwinpthread-1.dll