Instructions to download and install the latest g++ 64 bit compiler from http://www.msys2.org/

Follow installation instructions on(http://www.msys2.org/).

Note that you will have to stop and restart the MSYS2 command line tool several times. To do this, close the window and then run C:\msys64\msys2_shell.

When pacman ( package manager ) reports "there is nothing to do" run it once more with the command

 pacman -S mingw-w64-x86_64-toolchain 

Ensure the compiler is in the path.

Install VSCODE

Fetch the latest code from the repo

Start VSCODE

Open the folder containing the cloned repository

Start the build ( F9 key )