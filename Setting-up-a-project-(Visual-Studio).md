# Introduction
This page tries to briefly introduce You how to set up a project on Windows using Visual Studio so You can work with RadioStream.  

### nana  
First build your nana library, here are some usefull links:  
-    http://nanapro.org/en-us/blog/2016/05/an-introduction-to-nana-c-library/
-    https://github.com/qPCR4vir/nana-docs/wiki/Installation
-    http://nanapro.org/en-us/blog/2017/01/the-easiest-way-to-install-nana-for-visual-studio/   

In my opinion the easiest way to do it is go to the folder where You downloaded nana and use one of already set up Visual Studio solutions, for example:  
D:/nana 1.5.0/nana/build/vc2015  
![nana vs solution](https://preview.ibb.co/kYCoYF/wiki_nana_vs_path.jpg)  
![nana vs solution](https://preview.ibb.co/jXEP7a/wiki_nana_vs_solution.jpg)  
After building such solution You should obtain corresponding lib files in the bin folder i.e.  
D:/nana 1.5.0/nana/build/bin/nana_v140_Debug_x86.lib (in case of debug/x86).
![nana compiled libs](https://image.ibb.co/dhkmLv/wiki_nana_libs_path.jpg)  
This .lib file is what You will need to link to your project. (it's for static linkage, it means that You don't need corresponding .dll)  

### BASS  
https://www.un4seen.com/  
BASS is fairly easy to work with, it already comes with precompiled lib for choosen platfroms. Be aware these are dynamically linked, it got corresponding dll you need to include where executable is. You can find the lib and header files under bass24/c/ folder, for me it is :  
D:/bass24/c/bass.h  
D:/bass24/c/bass.lib  
DLL file rests in the root folder of bass i.e.
D:/bass24/bass.dll (there is also 64 bit version under D:\bass24/x64/bass.dll)
![bass dll path](https://preview.ibb.co/nnCcSa/wiki_bass_dll_path.jpg)
![bass lib header path](https://image.ibb.co/dKn0fv/wiki_bass_libheader_path.jpg)
### JSON for modern C++  
https://github.com/nlohmann/json  
This is header only library, u don't need to do anything beside including header file to your project. It is stored in the src file in the repository.

## Putting it all together  
Once You did all that You are ready to make a Visual Studio Solution for your RadioStream project. There are five steps needed to achieve that. While doing all of this be sure for which mode (release/debug) and platform (x86/x64) you are editing. Changing them in the middle of configuration can lead to many problems.
#### 1. RadioStream files  
Download the RadioStream repository files (mainly "src" and "include" folders) and place it where your Visual Studio Project is residing). After that don't forget to add them to your project in Visual Studio ("add existing items").

#### 2. Include directories  
Set additional include directories to "include" folders of our libraries. You can do that in the "Project Properties" under "C++>General>Additional Include Directories". After it should look like this:  
![Additional Includes](https://image.ibb.co/eX0Wna/wiki_additional_includes.jpg)
#### 3. Library directories  
Set additional library directories to folders where your .lib files are stored. You can do that in the "Project Properties" under "Linker>General>Additional Library Directories". After it should look like this:  
![Additional Libraries](https://image.ibb.co/hGNcSa/wiki_additional_libraries.jpg)
#### 4. Additional dependencies
Set additional dependencies (tell Visual Studio which .lib files should it use) by writing all names of your .lib files one after another. You can do that in the "Project Properties" under "Linker>Input>Additional Dependencies". After it should look like this:  
![Additional Dependencies](https://image.ibb.co/hOJHSa/wiki_additional_dependencies.jpg)
#### 5. Runtime library
Go to the "C++>Code Generation>Runtime Library" and set it either to "Multi-threaded Debug" or "Multi-threaded" depending on which mode You are using to compile.  

After doing all of that You should be able to compile and run RadioStream. If have any questions, pm me or send and Issue.
