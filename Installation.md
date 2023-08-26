<!-- 
# Automatic Installation

ReaCoMa 2.0 can be installed relatively automatically by running one of the scripts I have prepared. They are OS dependent.

## Mac and Linux

Run the following command in your terminal:

`curl -sL unix.reacoma.xyz | sh`

## Windows

`Invoke-WebRequest -Uri https://t.ly/eIUk -OutFile install_reacoma.ps1; ./install_reacoma.ps1; Remove-Item install_reacoma.ps1`

## Post Script

Once you've run either of these you should read the [Usage](https://github.com/ReaCoMa/ReaCoMa-2.0/wiki/Usage) section.

These scripts perform the manual installation steps and will download any dependencies that are required. For a list of files which are downloaded in this process (if you want to delete them later) see [this FAQ](https://github.com/ReaCoMa/ReaCoMa-2.0/wiki/FAQ#what-files-does-reacoma-install) question. -->

# Manual Installation

## Step 1 (Downloading ReaCoMa)
Step 1 is to download ReaCoMa 2.0 from the [releases page](https://github.com/ReaCoMa/ReaCoMa-2.0/releases/). The ReaCoMa 2.0 folder from the release asset should be copied to somewhere memorable on disk. 

## Step 2 (Install ReaImGui)
Step 2 is to download the [ReaImGui](https://github.com/cfillion/reaimgui) library. This is the engine which powers the interface of ReaCoMa 2.0.

There are **two** ways that you can manage the installation of the ReaImGui library, each with their own set of pros and cons. Ultimately, all you need to do is have the correct version of the shared library in REAPER's UserPlugins folder. Choose **ONE** of the following methods.

### Method 1 (ReaPack)

[ReaPack](https://reapack.com/) is a package manager for REAPER. If you've never used it before, it is a tool for simplifying the installation, updating and management REAPER extensions and scripts.

1. Go to "manage repositories" and make sure you are subscribed to the ReaTeam extensions.
2. Go to "browse packages" and search for ReaImGui by Christian Fillion. 
3. Right click, install.
4. Restart REAPER

### Method 2 (Manual)

This method means you don't need to install or use ReaPack, which can be much more straightforward. However, you'll need to manage updates of the shared library if it needs to be changed.

1. Go to the releases page of ReaImGui's github: https://github.com/cfillion/reaimgui/releases
2. Select the appropriate release for your processor and operating system. I'm using an ARM processor on macOS so I would choose `reaper_imgui-arm64.dylib`. If you use a 64 bit intel processor on windows you would select `reaper_imgui-x64.dll`, for example
3. Once you've downloaded this shared/dynamic library move it to your UserPlugins folder. Unless you already know the path, the easiest way to find this is to click the options menu in REAPER, and to then follow the link to the "Resource Path".
4. Restart REAPER.

## Optional Step 3 (Command-line Tools)

> ⚠️ **Warning**! This step is optional. The distributed ReaCoMa versions now come with bundled command-line tools.

You'll also need to have the command line tools available somewhere on your computer. These are actually bundled with the GitHub releases, however if you manage your own installation entirely you'll need to get these yourself.

1. Download the most recent build from https://www.flucoma.org/download
2. Move the executables anywhere on your system, it is only important that they exist in a location which will not change and which you can remember.
3. Set the path to the executables in the `config.lua` file inside the ReaCoMa 2.0 folder. For example:

```lua
reacoma.binaries = "~/path/to/binaries"
```

Once you've completed steps 1, 2 and 3 you should read the [Usage](https://github.com/ReaCoMa/ReaCoMa-2.0/wiki/Usage) section.


