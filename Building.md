# Introduction

An outline of how to get the project building on your machine. The supported platforms are Linux and Windows.

The **root** directory in this case refers to the root of the project directory

Text enclosed in **<>** is a variable that is specific to your setup (**EG:** the project directory location)

When given **<A/B>**, it means to choose either one that is relevant to your case (A or B)

**NOTE(LINUX):** For AMD cards, I mainly test against the AMDVLK driver

**NOTE(LINUX):** Currently only supporting Ubuntu 16.04 and above

**NOTE(Windows):** I realize most people on Windows are not used to navigating their file directories on the commandline. Here's a small tip, clicking the address bar in the **File Explorer** and entering **cmd** will open the command prompt in that directory

# Tools Required

* Git (For Windows, make sure it is installed in your PATH)

* CMake (For Windows, make sure it is installed in your PATH. Version 3.7.2 or above required)

* Visual Studio 2017 or above (Windows)

* Vulkan SDK

* Clang (Linux)

* Alsa Dev Headers (Linux)

* X11 Dev Headers (Linux)

* Wayland Dev Headers (Linux)

* Wayland Extension xml for proper wayland windowing support

* glslc compiler

To install these dependencies on Ubuntu 16.04(Vulkan SDK and git are not included):

`sudo apt-get install cmake clang libasound2-dev libx11-dev libwayland-client0 libwayland-dev libxkbcommon-dev`

# Build Steps

* Git clone the project. Use your preferred git graphical frontend or enter this into the commandline:

`git clone https://github.com/edrickhong/Cu`

* Enter the root of the project directory
* Create directories: **Make** and **bin**
* Make a copy of **RefCMakeLists.txt** and rename it to **CMakeLists.txt**
* Open a terminal and enter the **Make** directory (**Windows**: enter 'cmd' into your file explorer address bar)

* Now enter the respective cmake command

**Linux:**
`cmake ..`

**Windows:**
`cmake -G "Visual Studio 15 2017 Win64" ..`

* Build the project using the output makefile or sln file



# Additional

**NOTE(Windows):** The provided **build build_win32.bat** file is provided to build the project while the program is running in MSVC. **build_win32.bat** script assumes that Visual Studios is installed in the **default C: drive and directory**. If this is not the case, edit the line with vcvarsall.bat to reflect that of your machine's

 **NOTE(Windows):** In order to get the CMDLINE asset importer working, you have to copy **assimp-vc140-mt.dll** to the same directory as the importer executable (**bin\\<Debug/Release>**). **assimp.dll** can be found in the **extlib** folder

**NOTE(Windows)**: You will want to change the **Working Directory** of the executable for Visual Studio setups. In your **Solution Explorer**, right click on the solution and select **Properties > Configuration Properties > Debugging > Working Directory**. 
Change it to **bin\\<Debug/Release>**  

**NOTE:** In older builds, the binary dependencies are not automatically downloaded. They can be found [here](https://edrickhong.github.io/Pages/cu_additional.zip). Uncompress the file into the root directory
