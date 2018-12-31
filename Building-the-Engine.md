## Building on Windows

### Visual Studio 2017

You can build all of the modules with Visual Studio by following these steps.
* Build [wxWidgets](https://www.wxwidgets.org):
  * [Download and install wxWidgets v3.1.2 from here](https://github.com/wxWidgets/wxWidgets/releases/download/v3.1.2/wxMSW-3.1.2-Setup.exe).
  * Open the solution from `build\msw\wx_vc15.sln` from the wxWidgets installation folder.
  * Build with Debug/x64 and Release/x64 configuration.
* Build VisualScriptEngine:
  * Set the `WXWIDGETS_DIR` environment variable to the wxWidgets installation folder (by default C:\wxWidgets-3.1.2).
  * Generate project files with cmake to the `Build` directory.
  * Open the solution from `Build\VisualScriptEngine.sln`.
  * Build the solution.

### Other compilers

The following compilers are tested for the core modules.
* Windows
  * Visual Studio 2017
* Linux
  * gcc-7
  * clang-5.0
* OSX
  * XCode 10