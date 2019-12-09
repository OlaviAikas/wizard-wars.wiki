# Help page: Compiling and debugging with Visual Studio Code
by Mihails

## Changes
Now the .gitignore no longer contains .vscode. This is done for a purpose: now you can build the project directly in VS Code!

## Great, how?
Open the folder wizard-wars in VS Code. Press Ctrl+Shift+B (on Linux) or ⇧⌘B (on Mac). This will open the Build Tasks dropdown. Select the "Make and run game" target (for now this should be the only one in the list so press Enter to run it). This will run `make` and `./game`.

## What's that debugging thing?
Open the debugging tab in VS Code (the bug icon in the sidebar). Next to the green play button there should be selected "(gdb) Make a debugging version and launch" in the dropdown. Press the button and `make debug` (which compiles with symbols) and `gdb ./game` will be run. Thanks to the integration of gdb into VS Code, whenever you have an exception, such that a segmentation fault, the line to blame will be automatically highlighted in VS Code. Use the debug controls (toolbar that appears when you debug). You can also hover over variables to discover their contents and use the `print name_of_the_variable_in_the_source_code` command of gdb in the debug console (that requires typing `-exec print variable` because VS Code).

### Debugging doesn't work! Errors!
You probably don't have the [C++ extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) of VS Code.

## Learn more
* [Build tasks documentation](https://code.visualstudio.com/Docs/editor/tasks)
* [Debugging in VS Code documentation](https://code.visualstudio.com/docs/editor/debugging)