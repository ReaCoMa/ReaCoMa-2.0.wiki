
# Automatic Installation

ReaCoMa 2.0 can be installed relatively automatically by running one of the scripts (depending on your OS) I have prepared.

For macOS or other UNIX platforms run:

`curl -sL https://git.io/JRrrd | sh`

For windows you can run:

`Invoke-WebRequest -Uri https://git.io/JEwUO -OutFile install_reacoma.ps1 && ./install_reacoma.ps1 && Remove-Item install_reacoma.ps1`

Once you've run these commands you should read the [Usage](https://github.com/ReaCoMa/ReaCoMa-2.0/wiki/Usage) section.

# Manual Installation

## Step 1 (Downloading ReaCoMa)
Step 1 is to download ReaCoMa 2.0 from [here](https://github.com/ReaCoMa/ReaCoMa-2.0/archive/refs/heads/main.zip). Keep the folder that you just downloaded in a safe place that won't need to be moved. It does not matter where it goes, only that you know how to find it later.

This folder contains the ReaCoMa scripts.

## Step 2 (Install ReaImGui)
Step 2 is to download the ReaImGui library. This is the engine which powers the interface of ReaCoMa 2.0.

There are **two** ways that you can manage the installation of the ReaImGui library, each with their own set of pros and cons. Ultimately, all you need to do is have the correct version of the shared library in REAPER's UserPlugins folder. Choose **ONE** of the following methods.

### Method 1

ReaPack is a package manager for REAPER. If you've never used it before, it is a tool for simplifying the installation, updating and management REAPER extensions and scripts.

1. Go to "manage repositories" and make sure you are subscribed to the ReaTeam extensions.
2. Go to "browse packages" and search for ReaImGui by Christian Fillion. 
3. Right click, install.
4. Restart REAPER

### Method 2

This method means you don't need to install or use ReaPack, which can be much more straightforward. However, you'll need to manage updates of the shared library if it needs to be changed.

1. Go to the releases page of ReaImGui's github: https://github.com/cfillion/reaimgui/releases
2. Select the appropriate release for your processor and operating system. I'm using an ARM processor on macOS so I would choose reaper_imgui-arm64.dylib. If you use a 64 bit intel processor on windows you would select reaper_imgui-x64.dll for example.
3. Once you've downloaded this shared/dynamic library move it to your UserPlugins folder. Unless you already know the path, the easiest way to find this is to click the options menu in REAPER, and to then follow the link to the "resource path".
4. Restart REAPER.

## Step 3 (Command-line Tools)
You'll also need to have the command line tools available somewhere on your computer. If you already have them from a previous ReaCoMa 1.0 install, then you won't need to do this again. However, if you are new:

1. Download the appropriate build from https://www.flucoma.org/download/
2. Move the executables anywhere on your system, it is only important that they exist in a location which will not change and which you can remember.

## Step 4 (Run a script!)

The final stage of this process is to run any of the ReaCoMa 2 scripts. To do this, open the action menu in REAPER (Shift + /) and select `ReaScript: Run ReaScript (EEL2 or lua)...`. Then select any of the scripts named like fluid-nmf.lua, fluid-noveltyslice.lua, for example. These scripts are found inside the ReaCoMa-2.0 folder which was downloaded in Step 1.

If you used the automatic installation method then the ReaComa folder will be in the REAPER "Resource Path".

If you used the manual installation method then you will have chosen the download location of the ReaCoMa 2.0 code. The scripts will be inside this location.

If you used the manual installation method you will be prompted to select the location of the FluCoMa command-line executables which were downloaded in Step 3.


