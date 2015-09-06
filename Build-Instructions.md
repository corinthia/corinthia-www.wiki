## 1: Download and install tools
### All Platforms:
- git	1.9.0	http://git-scm.com/  
- cmake	3.1	http://www.cmake.org/download/

### Specific Platforms:
**Windows**	
- visual studio	2013	https://www.visualstudio.com/	Free for open source developers  

**Linux**
- gcc	4.8.4	https://gcc.gnu.org/	 
- g++	4.8.4	https://gcc.gnu.org/	Only needed for editor  
- make	3.81	https://www.gnu.org/software/make/	   

**OS**-X	
- Xcode	6.4	https://developer.apple.com/xcode/downloads/  	 


## 2: Get  the source

     mkdir incubator-corinthia 
     cd incubator-corinthia
     git clone TODO

We use the following branches:  
- Name  
- Description  
- Master	Default, Main development branch  
- Stable	Copy for master, after confirming all test passes  
- Release_0.1	First official release
  
Please make patches only to master or to the specific branch you are working on.  

### 3: Get the required libraries
  
Corinthia source release does not contain makefiles or microsoft solutions, instead,  cmake (see http://www.cmake.org) is used to generate the build files needed on a given platform. The build process can be adapted (TODO)
  
## Builds
___

** TODO: This must yet be edited and you should not yet try to follow these instructions because it contains wrong information right now.  This section should move to it's own page, once I worked how to avoid this page turning up in top level links **

** TODO:  currently, throughout, 'incubator-corinthia' is used.  Once the repo is up, this needs to be exchanged.**

### Android
Not avilable yet.
### IOS (iPad / iPhone)
Not avilable yet.

___

### Linux (Ubuntu) 

**Requirements**
You need the following tools: 
- git  
- gcc  
- g++  
- make  
- cmake (min. version 3.1) 
 
**Libraries**
- libxml2-dev  
- libsdl2-dev  
- libsdl2-image-dev  
- libqt5webwidget-dev (optional only for editor, NON-Apache conform license)  
- libqt5webkit5-dev (optional only for editor, NON-Apache conform license)  

**Prepare to generate (one time work)**
The tools must be installed first:
  
    sudo apt-get install git gcc g++ make cmake  

Then the libraries must be installed:

    sudo apt-get install libxml2-dev libsdl2-dev libsdl2-image-dev  
    sudo apt-get install libqtwebwidget5-dev libqt5webkit5-dev

You need CMake in at least version 3.1. Some distributions (such as Ubuntu 14.04) currently ship with old versions. Here's how to download & build the latest version from source:
  
    wget http://www.cmake.org/files/v3.2/cmake-3.2.2.tar.gz  
    tar xvf cmake-3.2.2.tar.gz  
    cd cmake-3.2.2  
    ./bootstrap  
    make  
    sudo make install  

To check out the source, do the following:
  
    mkdir incubator-corinthia  
    cd incubator-corinthia  
    [TODO] git clone [add addy of new GitHub repos] 

**Building Corinthia**  
First time build, which includes generating makefiles:
  
    cd incubator-corinthia  
    git pull  
    mkdir build  
    cd build  
    cmake -G "Unix Makefiles" ..  
    make  

Note that the build directory should be different from the source directory. The example above uses a subdirectory of the source directory, which is fine - but you can also use one in a completely different  location as well.  

**To rebuild the source, do the following:**
  
    cd inbubator-corinthia  
    git pull  
    cd build  
    make  

- If you work locally or in a branch (recommend) do not do a "git pull".  
- If you want to build the editor, which is based on a non-conforming Apache license, please do:  

    `cmake -G "Unix Makefiles" -D NONCONFORM_APACHE=1 ..`  

**Testing Corinthia**   

    cd inbubator-corinthia  
    ./build/bin/dfutil -test ./tests   
___

### OS-X

**Requirements**  
    Please see Linux (Ubuntu)  

**Prepare to generate (one time work)**  
    Please see Linux (Ubuntu)  

**Building Corinthia**  
    Please see Linux (Ubuntu) for command line builds 
 
**First time build using x-code:** 
 
    cd incubator-corinthia  
    mkdir build  
    cd build  
    cmake -G "Xcode" ..  
    <run Xcode>  

**Testing Corinthia**  
    Please see Linux (Ubuntu)  

___

### Windows
**Requirements** 
You need the following tools:  
- git 
- Microsoft Visual Studio (we test with different versions)   
- cmake (min. version 3.1)  

And the following libraries:  
- 32 bit  
- 64 bit  

Optional: [TODO: what did the x's originally mean?  32/64 bit perhaps?]  
- libxml2-dev	x	x	   
- libsdl2-dev	x	x	   
- libsdl2-image-dev	x	x  	 
- iconv	x	x	   
- zlib	x	x	   
- qtbase5-dev	 	x	only for editor, non-conform apache license  
- libqt5webkit5-dev	 	x	only for editor, non-conform apache license  

**Prepare to generate (one time work)** 

Download and install tools:  
- git	http://git-scm.com/  
- cmake	http://www.cmake.org/download/  
- visual studio	https://www.visualstudio.com/  

To check out  the source, do the following: 
 
    mkdir incubator-corinthia  
    cd incubator-corinthia  
    [TODO] git clone [Add link to new repos]  

Then the libraries must be installed. Finding the libraries in a 32bit and 64bit is a challenge, we have however made a zip available with the libraries as needed.  
[TODO]
You can find the zip here http://people.apache.org/~jani/corinthia_winlibs.zip. We also provide the source with VC solution files http://people.apache.org/~jani/corinthia_winLibs_source.zip  

Manually downloaded libraries:
    
    cd incubator-corinthia  
    mkdir build  
    mkdir build\target_bin  
    mkdir build\target_include  
    mkdir build\target_lib  

[TODO: not quite sure about the two lines?]  
copy downloaded files  
Using our libraries:  

    cd incubator-corinthia  
    mkdir build.win32  
    cd build.win32  
    unzip corinthia_winlibs.zip  
    cd ..  
    mkdir build.win64  
    cd build.win64  
    unzip corinthia_winlibs.zip

Note that the build directory should be different from the source directory. The example above uses a subdirectory of the source directory, which is fine - but you can also use one in a completely different location as well  

**Building Corinthia**
  
First time build, which includes generating visual studio solution files:  

    cd incubator-corinthia  
    git pull  
    cd build.win32  
    cmake -G "Visual studio 12" ..  
    <open solution file and make project>  
    cd ..\build.win64  
    cmake -G "Visual studio 12" -A x64 ..  
    <open solution file and make project>  

To rebuild the source, do the following:  

    cd incubator-corinthia  
    git pull  
    cd build.win32  
    <open solution file and make project>  
    cd ..\build.win64  
    cmake -G "Visual studio 12" -A x64 ..  
    <open solution file and make project>  

- If you work locally or in a branch (recommend) do not do a "git pull".  
- If you want to build the editor, which is based on a non-conform apache license, please do:

    `cmake -G "Visual studio 12" -D NONCONFORM_APACHE=1 ..` 

**Testing Corinthia**  

     cd incubator-corinthia  
    ./build.win32/bin/dfutil -test ./tests  
    ./build.win64/bin/dfutil -test ./tests   
