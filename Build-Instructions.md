## 1: Download and install tools
### All Platforms:
**git**	1.9.0	http://git-scm.com/  
**cmake**	3.1	http://www.cmake.org/download/

### Specific Platforms:
**Windows**	visual studio	2013	https://www.visualstudio.com/	Free for open source developers  
**Linux**	gcc	4.8.4	https://gcc.gnu.org/	 
**Linux**	g++	4.8.4	https://gcc.gnu.org/	Only needed for editor  
**Linux**	make	3.81	https://www.gnu.org/software/make/	   
**OS**-X	Xcode	6.4	https://developer.apple.com/xcode/downloads/  	 


## 2: Get  the source
` mkdir incubator-corinthia`  
 `cd incubator-corinthia`  
 `git clone TODO `  

We use the following branches:
Name  
Description  
Master	Default, Main development branch  
Stable	Copy for master, after confirming all test passes  
Release_0.1	First official release  
Please make patches only to master or to the specific branch you are working on.  

### 3: Get needed libraries
  
Then the libraries must be installed. Finding the libraries in a 32bit and 64bit is a challenge (TODO)
 
Corinthia source release does not contain makefiles or microsoft solutions, instead,  cmake (see http://www.cmake.org) is used to generate the build files needed on a given platform. The build process can be adapted (TODO)
 
 
 
 
 
## Builds
### Android
Not avilable yet.
### IOS (iPad / iPhone)
Not avilable yet.
### Linux (Ubuntu)

### OS-X
### Windows