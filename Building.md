# Introduction

An outline of how to get the project building on your machine. The supported platforms are Linux and Windows.

The **root** directory in this case refers to the root of the project directory

Text enclosed in **<>** is a variable that is specific to your setup (**EG:** the project directory location)

When given **<A/B>**, it means to choose either one that is relevant to your case (A or B)

**NOTE(LINUX):** For AMD cards, I mainly test against the AMDVLK driver

**NOTE(LINUX):** Currently only supporting Ubuntu 16.04 and above

**NOTE(Windows):** I realize most people on Windows are not used to navigating their file directories on the commandline. Here's a small tip, clicking the address bar in the **File Explorer** and entering **cmd** will open the command prompt in that directory

**NOTE(Windows):** The Windows **build_win32.bat** script assumes that Visual Studios is installed in the **default C: drive and directory**. If this is not the case, edit the line with vcvarsall.bat to reflect that of your machine's

# Tools Required

* Git (For Windows, make sure it is installed in your PATH)

* CMake (For Windows, make sure it is installed in your PATH. Version 3.7.2 or above required)

* Visual Studio 2017 or above (Windows)

* Vulkan SDK

* Clang (Linux)

* Alsa Dev Headers (Linux)

* X11 Dev Headers (Linux)

* Wayland Dev Headers (Linux)

* Assimp Lib (Linux)

To install these dependencies on Ubuntu 16.04(Vulkan SDK and git are not included):

`sudo apt-get install cmake libassimp-dev assimp-utils clang libasound2-dev libx11-dev libwayland-client0 libwayland-dev`

# Build Steps

* Git clone the project. Use your preferred git graphical frontend or this into the commandline:

`git clone https://github.com/edrickhong/Cu`

* Enter the root of the project directory
* Download the assets from [here](https://drive.google.com/file/d/1l1TXOgOiO2f7MvgEg5Z_g0JwlinsWC7C/view?usp=sharing)
* Uncompress the asset file you downloaded. It should contain an **extlib folder**,**rsrc folder** and an **OBJ.comp** file. Move the **rsrc folder** and **extlib folder** to the root of the project
* Create directories: **Make** and **bin**
* Make a copy of **RefCMakeLists.txt** and rename it to **CMakeLists.txt**
* Open a terminal and enter the **Make** directory (**Windows**: Copy the path from your file browser and enter the following)

`cd /d <path to root. Right clicking will paste at cursor>`

* Now enter the respective cmake command

**Linux:**
`cmake ..`

**Windows:**
`cmake -G "Visual Studio 15 2017 Win64" ..`

* **No longer required as of commit(2d7ae0d3973de720c2f4cc7b5054f603bc38976d). Still can be used to build the engine while the debugger is running on Windows** . Go back to your root directory and run either the **build_linux.sh script on Linux** or **build_win32.bat on Windows**. You can build with either make or Visual Studios but the build scripts are required for building the shaders and dynamic code. The first time, you will have to run the build script again because the shader meta data compiler isn't build yet and will need to be run again to use it.

**NOTE(Linux):** The script assumes you will be using a chroot environment to build the project. To perform a standard build, edit the build script. The option is commented out in the script. To learn how to setup the build environment, click [here](Build_Environment)

# Additional

You will notice that the asset pack you downloaded also contains an **OBJ.comp** file. That is the file containing game object data. You can move this to the same location as the engine executable to load the game objects in the file (**bin/** on Linux, **bin\\<Debug/Release>** on Windows)

 **NOTE(Windows):**In order to get the CMDLINE asset importer working, you have to copy **assimp-vc140-mt.dll** to the same directory as the importer executable (**bin\\<Debug/Release>**). **assimp.dll** can be found in the **extlib** folder

**NOTE(Windows)**: You will want to change the **Working Directory** of the executable for Visual Studio setups. In your **Solution Explorer**, right click on the solution and select **Properties > Configuration Properties > Debugging > Working Directory**. 
Change it to **bin\\<Debug/Release>**  
