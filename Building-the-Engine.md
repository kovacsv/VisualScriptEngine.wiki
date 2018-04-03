## Building on Windows

### Visual Studio 2015

You can build all of the modules with Visual Studio by following these steps.
* Build wxWidgets (only if you want to build the test application):
  * Download wxWidgets 3.1.0 installer from [here](https://github.com/wxWidgets/wxWidgets/releases/download/v3.1.0/wxMSW-3.1.0-Setup.exe).
  * Install wxWidgets to the default location (C:\wxWidgets-3.1.0).
  * Open the solution from C:\wxWidgets-3.1.0\build\msw\wx_vc12.sln.
  * Build with Debug/x64, and Release/x64 configuration.
* Build VisualScriptEngine:
  * Open the solution from VisualScriptEngine\Make\VS\VisualScript.sln.
  * Build the solution.

### GCC

The GCC compilation happens with a makefile. It only works for the core modules.
* Build VisualScriptEngine:
  * Navigate to the VisualScriptEngine\Make\GCC folder.
  * Type `make`.