Download latest iricsdk-x.x.x.zip from https://github.com/i-RIC/iriclib/releases/latest (currently iricsdk-0.2.9.zip)

Create directory c:\iricdev\lib and extract iricsdk-x.x.x.zip into it

Add [CMakeLists.txt](https://github.com/scharlton2/solver/blob/main/CMakeLists.txt) from https://github.com/scharlton2/solver to the top of the solver project

In the CMakeLists.txt replace all occurrences of <BASENAME> with the basename of the executable you want to create (ie SToRM will create SToRM.exe).

In the same CMakeLists.txt file replace <ADD SOURCE FILES HERE> with a list of the source files (including header files) for the solver.

@TODO setup definition.xml file

Test the cmake build

     > cd solver.storm
     > mkdir _build
     > cd _build
     > cmake -DCMAKE_PREFIX_PATH=c:/iricdev/lib/install/iriclib-0.2.9/lib/cmake/iriclib -DCMAKE_INSTALL_PREFIX=INSTALL ..
     > cmake --build . --config RelWithDebInfo
     > cmake --build . --config RelWithDebInfo --target install

In .github\workflows\build.yml set <PACKAGE_DIR> to one of the following

    online_update\dev_src\packages\solver.cap\data
    online_update\dev_src\packages\solver.ceri1d\data
    online_update\dev_src\packages\solver.dhabsim\data
    online_update\dev_src\packages\solver.elimo\data
    online_update\dev_src\packages\solver.evatrip\data
    online_update\dev_src\packages\solver.evatrip_pro\data
    online_update\dev_src\packages\solver.fastmech\data
    online_update\dev_src\packages\solver.mflow\data
    online_update\dev_src\packages\solver.morpho2dh\data
    online_update\dev_src\packages\solver.nays2d+\data
    online_update\dev_src\packages\solver.nays2db\data
    online_update\dev_src\packages\solver.nays2dflood\data
    online_update\dev_src\packages\solver.nays2dflood_dev\data
    online_update\dev_src\packages\solver.nays2dh\data
    online_update\dev_src\packages\solver.nays2dv\data
    online_update\dev_src\packages\solver.nays3dv\data
    online_update\dev_src\packages\solver.nayscube\data
    online_update\dev_src\packages\solver.naysdw2\data
    online_update\dev_src\packages\solver.nayseddy\data
    online_update\dev_src\packages\solver.river2d\data
    online_update\dev_src\packages\solver.sac\data
    online_update\dev_src\packages\solver.srm\data
    online_update\dev_src\packages\solver.storm\data
    online_update\dev_src\packages\solver.utt\data
    online_update\dev_src\packages\solver.vel_estimate\data
