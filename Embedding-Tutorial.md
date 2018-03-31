In this tutorial we will learn how to create a simple application which embeds VisualScriptEngine. Before reading this tutorial I highly recommend you to understand the [[Source Structure]] and [[Building the Engine]] pages.

## Building the Engine

Follow the steps on the [[Building the Engine]] page. You will need only the Core Modules, but if you are on windows, it is highly recommended to compile the windows related modules, too.

## Linking the Engine to your Application

As the result of the previous step some binary library files are created. You have to link these to your application. Of course you have to add the Header folders of the modules to your applications include path.

You will need these modules:
* NodeEngine
* NodeUIEngine
* BuiltInNodes (optional, but recommended)
* WindowsAppSupport (optional, only if you are on windows, and don't want to do a lot of coding yourself)

## Embedding the Engine

You just have to implement some virtual functions and forward your input events to the engine. Ok, it isn't that simple, but this tutorial will guide you the through the required steps.

First of all you have to include the main entry point file for the engine.
```cpp
#include "NodeEditor.hpp"
```

Now you have to implement some interfaces.

_To be continued..._
