Download latest iricsdk-x.x.x.zip from https://github.com/i-RIC/iriclib/releases/latest (currently iricsdk-0.2.9.zip)

Create directory c:\iricdev\lib and extract iricsdk-x.x.x.zip into it

Add [CMakeLists.txt](https://github.com/scharlton2/solver/blob/main/CMakeLists.txt) from https://github.com/scharlton2/solver to the top of the solver project

In the CMakeLists.txt replace all occurrences of <BASENAME> with the basename of the executable you want to create (ie SToRM will create SToRM.exe).

In the same CMakeLists.txt file replace <ADD SOURCE FILES HERE> with a list of the source files (including header files) for the solver.

@TODO setup definition.xml file

Test the cmake build

     > cd storm
     > mkdir _build
     > cd _build
     > cmake -DCMAKE_PREFIX_PATH=c:/iricdev/lib/install/iricdev-0.2.9 -DCMAKE_INSTALL_PREFIX=INSTALL ..
     > cmake --build . --config RelWithDebInfo
     > cmake --build . --config RelWithDebInfo --target install



