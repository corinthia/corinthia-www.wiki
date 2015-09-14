##Requirements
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

##Prepare to generate (one time work) 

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

Copy downloaded files using our libraries:  

    cd incubator-corinthia  
    mkdir build.win32  
    cd build.win32  
    unzip corinthia_winlibs.zip  
    cd ..  
    mkdir build.win64  
    cd build.win64  
    unzip corinthia_winlibs.zip

Note that the build directory should be different from the source directory. The example above uses a subdirectory of the source directory, which is fine - but you can also use one in a completely different location as well  

##Building Corinthia
  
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

##Testing Corinthia  

     cd incubator-corinthia  
    ./build.win32/bin/dfutil -test ./tests  
    ./build.win64/bin/dfutil -test ./tests  