## Notes
Development was exclusively done on a Windows computer using VSCode only.  
I don't know if macOS, Linux and/or other IDEs require additional or different steps.  

## Requirements
To build the project, you'll need an IDE with [PlatformIO](https://docs.platformio.org/en/latest/integration/ide/pioide.html) support.  
Personally, I use VSCode with the PIO extension.  

The repo already contains a `platformio.ini` file with all necessary information.  

## Filesystem
This project employs "[LittleFS](https://github.com/littlefs-project/littlefs)" as a filesystem to store configuration data.  
The internal flash must first be partitioned accordingly, otherwise I/O operations will fail:  
1. In VSCode, under the PlatformIO extension menu, select 'Build Filesystem Image'.
  * This operation requires the use of [mklittlefs](https://github.com/earlephilhower/mklittlefs/releases/tag/3.0.0).
    *  A python script exists that will replace the env variable `MKSPIFFSTOOL` with this executable, but it was built for Windows only!
2. If successful, the filesystem will be built and can now be uploaded using 'Upload Filesystem Image' or `esptool.py`.

## Compiling
Compiling doesn't require much effort, just hit 'Build' and then upload the resulting `.bin` file to the MCU. 
PlatformIO will automatically download all libraries (and their dependencies) if not found.   
To program an ESP, its `BOOT` pin (GPIO0) must be pulled to ground **during** startup.

## Uploading
If uploading code to the ESP32 whilst it's already mounted on the board, the following pins may be used:  
![](https://i.imgur.com/pbJ4EKv.png)