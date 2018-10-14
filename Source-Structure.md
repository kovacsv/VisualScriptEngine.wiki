## Main Folders

The source contains the following folders:
* **Documentation:** Here you can find some documentation related stuff, like images.
* **Make:** Everything related to building the engine. No source code found here.
* **Source:** The source code. See the following sections for details.

## Source Modules

You can find some subfolders under the **Source** folder. Every folder contains a separate compilation unit (module).

### Core Modules

* **NodeEngine:** This module contains the code for the main engine. It implements the main logical and persistance layer of the application. No User Interface related codes found here.
* **NodeUIEngine:** This module is responsible for User Interface and Event handling. It is a platform independent layer, every platform specific operation is handled by interfaces.
* **BuiltInNodes:** This is an optional module which contains some basic functionality. It is highly recommended to use this module in your application because it contains implementations for the most common use cases.

### Test Modules

* **TestFramework:** This is a very simple unit testing framework used by the tests.
* **NodeEngineTest:** This is a platform independent automated test executable for all of the core modules.

### Application Modules
* **WindowsAppSupport:** This module contains some windows implementations of the required interfaces. If you would like to use the engine on windows, these codes can help you a lot.
* **WindowsEmbeddingDemo:** This is a minimal test application which embeds the engine. This is a good starting point to understand how embedding works.
* **wxWidgetsAppSupport:** This module contains some wxWidgets implementations of the required interfaces. If you would like to use the engine with the wxWidgets library, these codes can help you a lot.
* **WindowsTestApp:** This is a test application for the engine. In the application you can find examples for a lot of use cases. You can create 2D parametric drawings with this application.