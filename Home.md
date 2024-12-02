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

## Binary compression

* Added a BAT file that uses PowerShell to download zip file from https://github.com/runestubbe/Crinkler/releases/tag/v2.3
  * then extract it
  * then copy the 32-bit Crinkler.exe to solution dir
  * then rename it to link.exe
* Created a new ReleaseCompressed mode by copying settings from the Release mode
* In Linker > Command Line add following "Additional Options"
  * /CRINKLER /PRIORITY:NORMAL
* To make Visual Studio use Crinkler: Project Properties > VC++ Directories > Executable Directories: prepend `$(SolutionDir);` this'll make it find the `link.exe` in the solution directory, before the original linker executable.

Got following error while building

> 1>C:\USERS\VELIU\REPOS\SMOL\BUILD\SMOL-WIN32-RELEASECOMPRESSED\INTERMEDIATE\MAIN.OBJ : error LNK: Link-time code generation is not supported. Disable the 'Whole Program Optimization' option.

* Turn off C/C++ > Optimization > Whole Program Optimization -> No

* Now the executable size is 594 bytes!

* Crinkler does not recognize so many of the original Linker's options

```
1>Ignoring unknown argument '/ERRORREPORT:PROMPT'
1>Ignoring unknown argument '/INCREMENTAL:NO'
1>Ignoring unknown argument '/NOLOGO'
1>Ignoring unknown argument '/MANIFEST'
1>Ignoring unknown argument '/MANIFESTUAC:level='asInvoker' uiAccess='false''
1>Ignoring unknown argument '/manifest:embed'
1>Ignoring unknown argument '/DEBUG'
1>Ignoring unknown argument '/PDB:C:\Users\veliu\repos\smol\build\smol-Win32-ReleaseCompressed\smol.pdb'
1>Ignoring unknown argument '/OPT:REF'
1>Ignoring unknown argument '/OPT:ICF'
1>Ignoring unknown argument '/LTCG:incremental'
1>Ignoring unknown argument '/LTCGOUT:C:\Users\veliu\repos\smol\build\smol-Win32-ReleaseCompressed\intermediate\smol.iobj'
1>Ignoring unknown argument '/TLBID:1'
1>Ignoring unknown argument '/DYNAMICBASE'
1>Ignoring unknown argument '/NXCOMPAT'
1>Ignoring unknown argument '/IMPLIB:C:\Users\veliu\repos\smol\build\smol-Win32-ReleaseCompressed\smol.lib'
1>Ignoring unknown argument '/MACHINE:X86'
1>Ignoring unknown argument '/SAFESEH'
```

Let's fix them.

* Linker > Advanced > Error Reporting: from "PromptImmediately (/ERRORREPORT:PROMPT)" to ""
* Linker > General > Enable Incremental Linking: from "No (/INCREMENTAL:NO)" to ""
* Linker > General > Suppress Startup Banner > from "Yes (/NOLOGO)" to ""
* Linker > Manifest File > Generate Manifest File > from "Yes (/MANIFEST)" to "", Enable User Account Control (UAC) from "Yes (/MANIFESTUAC:)" to ""
* Linker > Debugging > Generate Debug Info: from "Generate Debug Information (/DEBUG)" to "", Generate Program Database File from "$(OutDir)$(TargetName).pdb" to ""
* Linker > Optimization > 
  * References from "Yes (/OPT:REF)" to ""
  * Enable COMDAT Folding from "Yes (/OPT:ICF)" to ""
  * Link Time Code Generation from "Use Fast Link Time Code Generation (/LTCG:incremental)"  to ""
  * Link Time Code Generation Object File from "$(IntDir)$(TargetName).iobj" to ""
* Linker > Embedded IDL > TypeLib Resource ID from "1" to ""
* Linker > Advanced > 
  * Randomized Base Address > from "Yes (/DYNAMICBASE)" to ""
  * Data Execution Prevention from "Yes (/NXCOMPAT)" to ""
  * Target Machine > from "MachineX86 (/MACHINE:X86)" or "MachineX64 (/MACHINE:X64)" to ""
  * Import Library > from "" to " " (looks like there is a default setting when it's empty. " " overrides that)
  * Image Safe Exception Handlers > from "Yes (/SAFESEH)" to ""

* Other options
  * /UNSAFEIMPORT "saves around 20 bytes." We don't do any DLL imports
  * /COMPMODE:VERYSLOW (tweak between SLOW and VERYSLOW)
* Looks like Win64 version does not work, also not needed because by default that'll create bigger executable sizes. so removed that one

## OpenGL - GLAD

* Previously I tried to write my own OpenGL loader using for only the OpenGL functions I've used. This time I'll start with GLAD first
* I can also go with OpenGL v1.1 that comes with Windows and not do any loading. That way, I also won't need to write any shaders.
* But I'll only go that path if I ever need to do it. i.e. if I realize I need to reduce amount of code to fit things into 4K bytes executable, then I can consider that path. For now, I want to write modern OpenGL.
* Visit https://gen.glad.sh/
  * Choose gl Version 4.6, Core. 
  * Check Loader (since we don't use SDL or GLFW for window creation)
  * created: https://gen.glad.sh/#generator=c&api=gl%3D4.6&profile=gl%3Dcore%2Cgles1%3Dcommon&options=LOADER 
* Copied glad files into project folder
  * added include folder for the header
  * added c file to the project
  * added opengl.lib and gdi.lib (?)
  * glad uses few CRT functions (strcmp, strstr, malloc, free etc). Either found simple implementations for them using ChatGPT, or assumed fixed returns from functions that use them, commented out things etc. 
  * using WGL created a context, and loaded OpenGL v4.6 via `gladLoaderLoadGL`
  * so that ReleaseCompressed mode works fine. 
* Unfortunately, the resulting executable was 5 KB, already passed the 4K limit, without adding any demo logic

## OpenGL - custom logic to load only the used functions

...

## Next

* instead of `GetAnyGLFuncAddress`, we know which OpenGL functions are from versions 1.0 and 1.1. Load them directly from opengl32.dll. And load the rest from wglGetProcAddress. See [smol/smol/glad/src/gl\.c at 1076e8262c9be2dc66b27fb7a8cb114752cb95c0 · vug/smol](https://github.com/vug/smol/blob/1076e8262c9be2dc66b27fb7a8cb114752cb95c0/smol/glad/src/gl.c#L737-L804)
* link math library `libm` to see how much the size increases