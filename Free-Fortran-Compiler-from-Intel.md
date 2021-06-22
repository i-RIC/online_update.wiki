Welcome to the online_update wiki!

# Intel is now giving away their oneAPI Fortran compiler for free.

## Direct download links

### oneAPI Base Toolkit w_BaseKit_p_2021.2.0.2871_offline.exe (3.5 GB)
https://registrationcenter-download.intel.com/akdlm/irc_nas/17768/w_BaseKit_p_2021.2.0.2871_offline.exe

### oneAPI HPC Toolkit w_HPCKit_p_2021.2.0.2901_offline.exe (1.2 GB)
https://registrationcenter-download.intel.com/akdlm/irc_nas/17762/w_HPCKit_p_2021.2.0.2901_offline.exe

I think the only requirements for Windows are [Visual Studio 2017/2019](https://visualstudio.microsoft.com/vs/) and Windows 10.  I also installed the
Linux version in an Ubuntu 20.04 virtual machine using apt.  [CMake](https://cmake.org/download/) support is spotty but, other than that it all
seems to work so far.

P.S. The Fortran compilers are included in the HPC Toolkit but it requires the Base Toolkit to be installed.

P.P.S I had to select the 'Custom Installation' option and unselect the 'Intel oneAPI DPC++/C++ Compiler' in order to install the basekit on my machine.  It has something to do with the video card.

### Fortran runtime
https://registrationcenter-download.intel.com/akdlm/irc_nas/17761/w_ifort_runtime_p_2021.2.0.616.exe



