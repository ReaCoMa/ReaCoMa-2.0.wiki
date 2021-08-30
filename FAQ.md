## How does ReaCoMa work?

ReaCoMa works by leveraging the ReaScript API. Lua script function as bridges between the FluCoMa command line tools and ask them to operate on the media items created and stored in the REAPER session. When slices are made, or new outputs are created by these command-line tools, they are automatically inserted or used to update the REAPER session. The following steps describe roughly how the lifecycle of a ReaCoMa script works:

1. Lua script is executed
2. GUI is launched
3. Parameters are set by user
4. ReaCoMa forms a command-line call
5. FluCoMa command-line executables perform function
6. ReaCoMa extracts output
7. ReaCoMa updates REAPER session

## How do I run a script?

Once ReaCoMa has been installed properly (see [installation](https://github.com/ReaCoMa/ReaCoMa-2.0/wiki/installation)) the ReaCoMa scripts are available directly within the source code following the convention of fluid-*.lua. If you used the automatic installation method, ReaCoMa will be in the `Scripts` directory in the REAPER "Resource Path". 

## It's annoying to have to run an action to run a script. How can I make this easier?

You can bind individual scripts to custom actions in REAPER. I've provided instructions for how to do this in the ReaComa 1.0 tutorial video series. The link to that video is here:

https://youtu.be/ejQu06GDDXE?t=28

## How do I use the interface?

The interface for ReaCoMa offers range inputs for manipulating the parameters of the process that will be executed. When you want to perform the slicing or decomposition process you can press the appropriate button at the top of the interface or press enter.

Some people, myself included find editing the sliders tedious. You can use tab and the keyboard to edit the parameters with more precision.

## What files does ReaCoMa install?

1. ReaCoMa folder. If you used the manual installation method you will have put this wherever you wanted to. If you used the automatic installation it will be in the "Resource Path". You can find this by going to Options -> Show Resource Path.

<p align="center">
<img src="assets/resource-path.jpg" width="80%" height="80%">
</p>

2. ReaImGui Shared library. This is located in the "Resource Path" in the "UserPlugins" folder.

3. FluCoMa executables. If you used the manual installation method you will have put this wherever you wanted to. If you used the automatic installation method it will be in the /bin folder inside the ReaCoMa folder. The ReaCoMa folder is in the `Scripts` directory inside the "Resource Path".