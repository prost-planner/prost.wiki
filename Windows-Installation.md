

# This page is currently under construction

## Installing PROST under Windows

- Download Flex and Bison binaries from [WinFlexBison](https://github.com/lexxmark/winflexbison). You need both executables, commonly named as win_bison.exe and win_flex.exe. In the following we assume Flex and Bison are located at C:\prost_libs\win_bison.exe and C:\prost_libs\win_flex.exe.

- Add the location of Flex and Bison to the CMake variables: the variable [BISON_EXECUTABLE](https://cmake.org/cmake/help/v3.7/module/FindBISON.html) has to point to C:\prost_libs\win_bison.exe and the variable [FLEX_EXECUTABLE](https://cmake.org/cmake/help/v3.7/module/FindFLEX.html) has to point to C:\prost_libs\win_flex.exe. In Visual Studio 2019 you can view these variables by checking the 'Show advanced variables' checkbox in the CMakeSettings.json window.