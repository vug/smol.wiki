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
* x64 debug and config ends up under solution_dir\x64\{debug,Release} whereas x86 end up under solution_dir\{debug,release}