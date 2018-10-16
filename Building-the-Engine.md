## Building on Windows

### Visual Studio 2017

You can build all of the modules with Visual Studio by following these steps.
* Run the `Tools/GetDependencies.py` python script.
* Build wxWidgets (only if you want to build the test application):
  * Open the solution from `Dependencies/wxWidgets-3.1.1/build/msw/wx_vc15.sln`.
  * Build with Debug/x64 and Release/x64 configuration.
* Build VisualScriptEngine:
  * Open the solution from VisualScriptEngine\Make\VS\VisualScript.sln.
  * Build the solution.

### GCC

The GCC compilation happens with a makefile. It only works for the core modules.
* Build VisualScriptEngine:
  * Navigate to the VisualScriptEngine\Make\GCC folder.
  * Type `make`.