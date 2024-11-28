# Steps to prepare this repo

## Create repo and solution
* Create this git repo on GitHub
* Clone it to my machine under repos folder
* Start Visual Studio 2022
* Create New Project
* Empty Project
* Choose repos folder
* Uncheck "Place solution and project in the same directory"
* project name: smol, solution name: smol -> repos\small\small

## Hello world

* Solution Explorer > Source Files > New Item > small\main.cpp 
* include print and std::println("Hello, World!"). It'll complain about namespace std not having a member println
* right click on "smol" project > All Configurations, All Platforms > C++ language standard > `/std::c++latest`
* build and run for each config, observe executable locations
* x64 debug and config ends up under solution_dir\x64\{debug,Release} whereas Win32/x86 end up under solution_dir\{debug,release}
  * Because Configuration Properties > General Properties > Output Directory for x64 is `$(SolutionDir)$(Platform)\$(Configuration)\` and for Intermediate Directory it is `$(Platform)\$(Configuration)\`, whereas the same in Wind32/x86 are `$(SolutionDir)$(Configuration)\` and `$(Configuration)\` respectively
  * Replace all with `$(SolutionDir)build\$(ProjectName)-$(Platform)-$(Configuration)\` and `$(SolutionDir)build\$(ProjectName)-$(Platform)-$(Configuration)\intermediate` This totally reduces the amount of folder clutter!

## Turn off CRT for Release mode

Let's keep CRT in Debug mode, so that we can use it for development, comparisons etc.

* project properties > for Debug config > Code Generation > Runtime Library -> from "Multi-threaded Debug DLL (/MDd)" to "Multi-threaded Debug (/MTd)". This is not that important, but we'll make release mode /MT so keep debug in solidarity
  * Same for Release: from "Multi-threaded DLL (/MD)" to "Multi-threaded (/MT)"
* To disable CRT for Release: Project Properties > Linker > Input > "Ignore All Default Libraries" > "Yes (/NODEFAULTLIB)"

At this point, the hello world with println should only work in Debug since we don't have CRT. Observed that Debug mode has `_DEBUG` preprocessor macro defined, and Release mode has `NDEBUG`. Since these are VS default, I don't want to change them. Just wrap `#include <print>` and `println` call between `#ifdef _DEBUG` and `#endif`.

With this Debug mode should run fine, but Release mode should fail to build with two errors

* 1>main.obj : error LNK2001: unresolved external symbol @__security_check_cookie@4
* 1>LINK : error LNK2001: unresolved external symbol _mainCRTStartup

* Fix first error by disabling stack protection in Release mode: Project Properties > C/C++ > Code Generation > Security Check > from "Enable Security Check (/GS)" to "Disable Security Check (/GS-)"
  * this replaces the error with a warning: "1>cl : command line  warning D9025: overriding '/sdl' with '/GS-'"
  * Turning off SDL (Security Development Lifecycle) fixed this warning for me. Project Properties > C/C++ > General > SDL > from "Yes (/sdl)"  to "No (/sdl-)"

* To handle the second error, let's apply a simple fix first (we might improve later) by explicitly setting the entry point name to "main" for Release mode
  * Project Properties > Linker > Advanced > Entry Point > "main"
* Now the project runs fine. Just to see that Release mode does something, temporarily change the return value of the main to 1.
  * Build and run release mode: "C:\Users\veliu\repos\smol\build\smol-Win32-Release\smol.exe (process 50088) exited with code 1 (0x1)."
* At this point, the executable is 2,560 bytes.
* Let's optimize for size instead of speed: Project Properties > C/C++ > Optimization > Optimization > from "Maximum Optimization (Favor Speed) (/O2)" to "Maximum Optimization (Favor Size) (/O1)"
* Build again. Executable size didn't change, but probably that's because we don't have any code. (Later should make a comparison)
* (When we introduce the executable compressor we should bring the release mode optimization back to speed and observe the difference between speed and size optimizations among compressed and uncompressed release modes)

## Next

* Print something to console
* include Windows.h
Don't need to do NOx API stuff because it only affects the  compilation time, but not the final executable size. Linker cuts out unused functions. -> Minimize API Usage

.
* Warnings
* reduce size in regular release mode
  * Disable Incremental Linking
  * Enable Link-Time Code Generation (LTCG)
  * Use /OPT:REF and /OPT:ICF (Remove unreferenced functions and identical COMDAT folding)
  * Use the /NODEFAULTLIB flag and manually add essential libraries like kernel32.lib <- we did this already
  * Disable Debug Information
  * -> then compare binary size again
* script to download crinkler and rename executable to linker.exe (?) (See smally or raster-gi)
* add a ReleaseCompressed mode that uses crinkler as linker
* link math library `libm` to see how much the size increases