## How does ReaCoMa work?

ReaCoMa works by leveraging the ReaScript API. Lua scripts manage the outputs of the FluCoMa command line tools by asking them to operate on the media items created and stored in the REAPER session. When slices are made, or new outputs are created they are automatically 


1. Lua script is executed
2. GUI is launched
3. Parameters are set by user
4. ReaCoMa forms a command-line call
5. FluCoMa command-line executables perform function
6. ReaCoMa extracts output
7. ReaCoMa updates REAPER session

## How do I run a script?

Once ReaCoMa has been installed properly (see [installation](https://github.com/ReaCoMa/ReaCoMa-2.0/wiki/installation)) the ReaCoMa scripts are available directly within the source code, following the convention of fluid-*.lua. If you used the automatic installation method, ReaCoMa will be in a default location.



## How do I use the interface?

## What files does ReaCoMa install?

1. ReaCoMa folder. If you used the manual installation method you will have put this wherever you wanted to. If you used the manual installation it will be in the "Resource Path". You can find this by going to Options -> Show Resource Path.

![Resource Path](./assets/resource-path.jpg)

2. 