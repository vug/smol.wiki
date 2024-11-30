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

## Console and Window

Get a console handle and write to that console with it

```
const HANDLE kStdOut = GetStdHandle(STD_OUTPUT_HANDLE);
const char message[] = "Hello, World!\n";
WriteConsoleA(kStdOut, message, sizeof(message) - 1, nullptr, nullptr);
```

Create a window, hide cursor, show it, and keep it open until ESC is pressed

```
const HWND hWindow = CreateWindowA("STATIC", "Smol", WS_OVERLAPPED, CW_USEDEFAULT, CW_USEDEFAULT, kWidth, kHeight, nullptr, nullptr, nullptr, nullptr);
ShowCursor(0);  // Hides mouse cursor over the window
ShowWindow(hWindow, SW_SHOW);
UpdateWindow(hWindow);
while (!GetAsyncKeyState(VK_ESCAPE)) {}
```

For this we've included Windows.h. We've just used

```
#define WIN32_LEAN_AND_MEAN
#define WIN32_EXTRA_LEAN
```

it should improve compilation time very slightly. Windows.h also comes with a set of inhibition flags to prevent inclusion of certain stuff

```
/*  If defined, the following flags inhibit definition
 *     of the indicated items.
 *
 *  NOGDICAPMASKS     - CC_*, LC_*, PC_*, CP_*, TC_*, RC_
 *  NOVIRTUALKEYCODES - VK_*
 *  NOWINMESSAGES     - WM_*, EM_*, LB_*, CB_*
 *  NOWINSTYLES       - WS_*, CS_*, ES_*, LBS_*, SBS_*, CBS_*
 *  NOSYSMETRICS      - SM_*
 *  NOMENUS           - MF_*
...
```

But we don't need to use them, because this only affect the compilation time, the linker does not bring the code related to unused functions to the final executable anyway.

We also demonstrated branching based on Debug vs Release via

```
const char* message = "Hi!";
#ifdef _DEBUG
  std::println(message);
#elif NDEBUG
    WriteConsoleA(kStdOut, message, sizeof(message) - 1, nullptr, nullptr);
#endif
```

At this point executable size is 3,584 bytes. And it is pretty much that whether I just to print to console, or just open a window, or do both. That's interesting...

## Warnings as Errors

* Increase warning level: Project properties > C/C++ > General > Warning Level: from "Level3 (/W3)"  to "Level4 (/W4)"
* Treat Warnings as Errors: from "No (/WX-)" to "Yes (/WX)"

This might become annoying, so we might turn the error thing off first for Release mode, then maybe for all

## Further Visual Studio Linker Tricks

to reduce size in regular release mode

* Disable Incremental Linking: Project Properties > Linker > General > Enable Incremental Linking > From "" to "No (/INCREMENTAL:NO)" (No size change)
* Enable Link-Time Code Generation (LTCG): Project Properties > C/C++ > Optimization > Whole Program Optimization > this was already "Yes (/GL)" for Release mode
* Project Properties > Linker > Optimization > References > was already "Yes (/OPT:REF)" (eliminates functions and data that are never referenced), Enable COMDAT Folding > was already "Yes (/OPT:ICF)"
* Project Properties > C/C++ > General > Debug Information Format > from "Program Database (/Zi)" to "None"
* Disable Debug Information in Release mode: Project Properties > C/C++ > General > from (forgot) to "None"
  * this causes following warnings
> 1>Previous IPDB and IOBJ mismatch, fall back to full compilation.

> 1>All 1 functions were compiled because no usable IPDB/IOBJ from previous compilation was found.
  * to fix them turn on multi processor compilation (don't know why) from "" to "Yes (/MP)"
* We've already set "/NODEFAULTLIB" However, Project Properties > Linker > Inputs has Additional Dependencies set to "$(CoreLibraryDependencies);%(AdditionalDependencies)"
  * CoreLibraryDependencies corresponds to: "kernel32.lib" "user32.lib" "gdi32.lib" "winspool.lib" "comdlg32.lib" "advapi32.lib" "shell32.lib" "ole32.lib" "oleaut32.lib" "uuid.lib" "odbc32.lib" "odbccp32.lib"
  * Let's clear it and only add the ones that are used/needed
  * got "error LNK2001: unresolved external symbol" for __imp__ShowCursor, __imp__UpdateWindow, __imp__GetStdHandle, __imp__WriteConsoleA, __imp__CreateWindowExA, __imp__GetAsyncKeyState, __imp__ShowWindow, __imp__ExitProcess 
  * [ShowCursor function \(winuser\.h\) \- Win32 apps \| Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-showcursor) is in User32.lib add that
  * Now only __imp__GetStdHandle, __imp__WriteConsoleA and __imp__ExitProcess left
  * [GetStdHandle function \- Windows Console \| Microsoft Learn](https://learn.microsoft.com/en-us/windows/console/getstdhandle) is in Kernel32.lib
  * Now it builds fine, but the executable is still 3,584 bytes. I guess that means, as long as we don't use functions from those libraries, they won't be included in the final executable anyway. 
* feels like this is the end of my knowledge, and Google + ChatGPT search/study reach for creating a small executable only using VS settings. 3,584 bytes. Next try Crinkler to reduce binary size.


## Next

* script to download crinkler and rename executable to linker.exe (?) (See smally or raster-gi)
* add a ReleaseCompressed mode that uses crinkler as linker
* link math library `libm` to see how much the size increases