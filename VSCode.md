This page should help you getting started with Microsofts VSCode IDE.

## Prerequisites

Please make install the VSCode IDE on your computer like explained here: https://code.visualstudio.com/docs/setup/setup-overview

## Initialization of project files

For configuring VSCode, it is essential to execute `cmake -DTOOLCHAIN=local/vm/remote -DUSE_IDE=vscode ..` from within the `build` directory. If you omit the TOOLCHAIN parameter, a local toolchain will be generated. 

## Usage

### General

Check out the following sites to learn about the IDE itself:
- https://code.visualstudio.com/docs/getstarted/userinterface
- https://code.visualstudio.com/docs/getstarted/keybindings
- https://code.visualstudio.com/docs/getstarted/tips-and-tricks

#### First Steps

1. Open VSCode
2. Dismiss the Welcome Screen
3. In menu `File->Open` navigate to four clone of this repository (FreeRTOS-Emulator)
4. Install the recommended extensions, if this popup appears:

    <img src="https://raw.githubusercontent.com/alxhoff/FreeRTOS-Emulator/master/.img/vscode_extensions.png" alt="Screenshot 1" width=400>
5. Open the Source files you want to edit

#### Shortcuts

For a full list of keybindings see: https://code.visualstudio.com/docs/getstarted/keybindings

The following ones are the most important:
- **F1**: Open Comand Palette (you can trigger almost every action from here)
- **F5**: Start Debugging session
- **CTRL/CMD+SHIFT+B**: Run Build Task
- **CTRL+SPACE**: Auto Completion

#### Tasks

You can trigger a task by
- Click `Tasks->Run Task...`
- Press **F1** and enter `?TODO?`

If the list of tasks is empty, you have not setup the project files correctly. Please run CMake with the appropriate parameters, first.

### Local Toolchain related

TODO

#### Tasks

The available tasks are just mapping to the respective Makefile targets:
- `TODO`
#### Debugging

Start a Debugging session by
- Pressing **F5**
- Pressing **F1** and enter `?TODO?`
- Click `?TODO?`

### Remote Toolchain related

TODO

#### Tasks

TODO

#### Debugging

TODO

#### Caveats using VSCode for Remote Development
While this approaches allow you to development in your normal system (f.e. Windows OS) with few slowdowns when editing files and navigating though the project, The performance when building and running the emulator isn’t that great due to the overheads of the remote development setup.

Especially starting a Debugging session takes some time as a gdbserver has to be launched on the Guest every time before entering the Debug Console is possible.

While the Docker-based setup is way more lightweight that the VirtualBox image, there are additional latencies running most of the make targets, as they first have to ensure that the latest version of the container image is downloaded and booted.

At the moment, it is not possible to have a look at the SYSOUT of the running executable, so you have to rely on the possibility to print out variable contents inside the GDB (Debugger) console or display them using Drawing statements.

## Modification of project files
Feel free to change the provided workspace settings and install additional extensions, but be aware of the fact, that the contents of the `.vscode` directory is overwritten every time you run CMake. As a workaround you might want to change the templates for the VSCode configuration which can be found in `config/vscode/` or if required comment the related `configure_file` statements out in the files `init_local_projects.cmake` and `init_remote_projects.cmake`.