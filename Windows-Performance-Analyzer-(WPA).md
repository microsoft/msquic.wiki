This page provides the install, setup and usage instructions for Windows Performance Analyzer (WPA) and use it to analyze MsQuic traces.

# Install Instructions

The following are currently only possible on Windows. Other platforms may be supported by WPA in the future.

## Install WPA

 - Download the latest the [ADK Preview](https://www.microsoft.com/en-us/software-download/windowsinsiderpreviewADK) to get the Windows Performance Toolkit (WPT).
   - Note: In the future, the WPA team plans to make it easier to install WPA outside of the ADK
 - Install the Windows Performance Toolkit

![](https://github.com/microsoft/Microsoft-Performance-Tools-Linux/blob/develop/Images/ADK_WPT.jpg)

 - Verify that this WPA version supports plugins
    - In Command Prompt
        ```dos
        "C:\Program Files (x86)\Windows Kits\10\Windows Performance Toolkit\wpa.exe" /?
        ```
    - Verify that these 2 command line WPA options are supported:
      - OPTIONS: **-addsearchdir PATH**. Adds a directory path to the plugin search path. ....
      - ENVIRONMENT VARIABLES: **WPA_ADDITIONAL_SEARCH_DIRECTORIES** - A semicolon (;) delimited list of additional directories to search for plugins. Equivalent to the -addsearchdir option.

## Install MsQuic WPA Plugin

**TODO**