* [Quick Panel](#quick-panel)
* [New Sketch](#new-sketch)

</br>

* [Select Board](#select-board)
* [Select Environment](#select-environment)
* [Find/Install Library](#findinstall-library)
* [Update Library](#update-library)
* [Remove Library](#remove-library)
* [Import Library](#import-library)
* [Examples](#examples)

</br>

* **Library Options**
* [Open Library Folder](#open-library-folder)
* [Rebuild Library List](#rebuild-library-list)
* [Extra Library Folder](#extra-library-folder)
* [Remove Extra Library Folder](#remove-extra-library-folder)

</br>

* [Compile](#compile)
* [Upload](#upload)
* [Clean](#clean)

</br>

* **Upload/Compile Options**
* [Overwrite Upload Speed](#overwrite-upload-speed)
* [Freeze Sketch](#freeze-sketch)
* [platformio.ini Untouch](#platformioini-untouch)
* [Open platformio.ini](#open-platformioini)

</br>

* [Show Deviot Console](#show-deviot-console)
* [Hide Deviot Console](#hide-deviot-console)

</br>

* [Show PlatformIO Terminal](#show-platformio-terminal)
* [Hide PlatformIO Terminal](#hide-platformio-terminal)

</br>

* [Programmer](#programmer)

</br>

* [Serial Port(s)](#serial-ports)
* [Change OTA Password](#)

</br>

* **Monitor Serial**
* [Start/Stop Monitor](#startstop-monitor)
* [Send](#send)
* [Send Persistent](#send-persistent)

## Quick Panel

The Quick Panel will allow you to search for each option available in **Deviot**. 

There are two options to open the *Quick Panel*:

1. From `Deviot Menu > Quick Panel`
2. From shortcut `ctrl+shift+q` (Any O.S)

When the Quick Panel is shown, you can type the option you are looking for.

## New Sketch

The main diference with the `New File` option of Sublime Text is, with Deviot's option you will end with a Arduino or C++ template.

Create a new sketch from `Deviot > New Sketch`, type the name of your sketch and select the destination folder, your sketch will be stored in `destination_folder/sketch_name/file(s)`

There are two ways to create a new file:

1. Enter `myfile.ino`, you will end with a file like this:

```cpp
//myfile.ino

void setup() {
  // put your setup code here, to run once:
}

void loop() {
  // put your main code here, to run repeatedly:
}
```
2. Enter `myfile.cpp`, you will end with this file:

```cpp
//myfile.cpp

#include <avr/io.h>
#include <util/delay.h>

int main(void){
    // put your main code here:
}
```

If you enter a name whitout extension, Deviot will use the Arduino template by default, but you can change this behavior from `Deviot Menu > Options > Use CPP on New File`, this way you will end with the c++ template.

## Select Board

PlatformIO, the core of Deviot, support more than 400+ boards. Deviot will show you the full list of boards from `Deviot Menu > Select Board`. You can select multiples boards from this option. You will note a `*` symbol at the beginning of each board selected.

After select a board, it will be considerated an environment. To work with a specific environment, you need to select it from `Deviot Menu > Select Environment`. Deviot will automatically choose the last board selected as active environment. You can note the active environment in the status bar*.

Deviot will recognize all your environments already initialized in your `platformio.ini`, it will be marked with `*` in the board list. Write `*` in the Quick Panel window to show only the selected boards. When you select a board with `*` it will be removed from the environment list and from `platformio.ini`.


* *Note that the information in status bar is only displayed when you have selected a `.ino`, `.pde`, `.cpp`, `.c` or `.S` file.*

## Select Environment

This option will show you all boards previously selected in `Deviot Menu > Select Board`. If you open a `PlatformIO Project` with environment already intialized, it will be listed in this option.

You can note the active environment from the status bar*. The active environment is used to `compile`, `upload` or `clean`. At this moment it's a global option. If you select an environment and move to other sketch/project with that environment not initialized, it will initialize it in the new sketch/project.

* *Note that the information in status bar is only displayed when you have selected a `.ino`, `.pde`, `.cpp`, `.c` or `.S` file.*

## Find/Install Library

PlatformIO manager has hundreds of libraries organized in a single platform. Deviot automatize this process, to search a library follow this steps:

1. Go to `Deviot Menu > Find/Install Library`
2. Enter a name or keyword to search a library.
3. Select a library from the result list to install it.

*Press esc to cancel*

Deviot will show the state of the installation in the console.

*The libraries will be installed in `~/.platformio/lib`*

## Update Library

If a library was updated by the owner, use this option to get the update in your machine.

*If you don't see a library already installed in the list, try using the option `Deviot Menu > Library Options > Rebuild Library List` and then `Update Library` again*

## Remove Library

Remove a library from the library manager.

*If you don't see a library already installed in the list, try using the option `Deviot Menu > Library Options > Rebuild Library List` and then `Remove Library` again*

## Import Library

Add `#include <Library.h>` in the current sketch. Note that this option will be only available when a `.ino`, `.pde`, `.cpp`, `.c` or `.S` file is open and selected.

## Examples

Browse over the examples availables in each installed library, including the libraries added with the `Extra Library Folder` option.

## Open Library Folder

Open the default library folder located in `~/.platformio/lib`

## Rebuild Library List

Deviot use a cache system to list the library already installed in your machine, if you install a library with an external PlatformIO instance, for example from the the terminal with `PlatformIO CLI`, run this option to update the list of libraries installed.

## Extra Librar Folder

Adds a new folder to store your libraries, your libraries should be stored like this:

```
[extra_library_folder]
├── library1
|	└── src
├── library2
|	└── src
└── library3
	└── src
```

The best example is to add the Arduino library folder, normally located in `~/Documents/Arduino/libraries`

*This option will add the `lib_extra_dirs` flag in your `platformio.ini`, if you don't want to keep this kind of flag after compile/upload, checks [platformio.ini Untouch](#platformioini-untouch)*

## Remove Extra Library Folder

If you previously setted an extra library folder, this option will be available to remove it.