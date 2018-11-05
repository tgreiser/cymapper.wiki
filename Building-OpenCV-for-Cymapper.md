Windows:

Follow instructions here under Windows instructions up until the `win_build_opencv.cmd`script:
https://github.com/hybridgroup/gocv

Before running `win_build_opencv.cmd`, do the following:
1. If you have Git for Windows installed, C:\Program Files\Git\bin\sh.exe messes with win_build_opencv.cmd because of some error with cmake, so either delete `sh.exe`, perhaps temporarily, or remove it from your path.
2. To prevent [missing DLL's](https://trello.com/c/d5JPuCyi), we will statically link the required libraries: Edit win_build_opencv.cmd to change [the step when it builds opencv](https://github.com/hybridgroup/gocv/blob/master/win_build_opencv.cmd#L35) so that it has -DBUILD_SHARED_LIBS=OFF as instructed by [this stackoverflow question](https://stackoverflow.com/questions/7583172/opencv-as-a-static-library-cmake-options), not ON as it comes.

Run  win_build_opencv.cmd as instructed and continue on until it says you're done.
