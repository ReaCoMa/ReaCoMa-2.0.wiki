# Configuration with reacoma.ini

ReaCoMa can be configured in some key ways using a `reacoma.ini` file. This file has to exist in a specific location, and has to conform to a certain format to work. It can be used to modify how ReaCoMa functions, such as determining which [FluCoMa CLI Binaries](https://github.com/flucoma/flucoma-cli) get used to process audio files and where the default location is for files that are created by ReaCoMa.

## Location of reacoma.ini

The `reacoma.ini` file has to exist in the `Scripts` folder in the REAPER resource path.

To find the resource path (and thus the Scripts folder) you can access it via the menu Options -> Show REAPER resource path.

<img width="808" alt="image" src="https://github.com/ReaCoMa/ReaCoMa-2.0/assets/13281862/11516a44-81c2-40b4-8f5e-3fa226e0da39">

So for macOS the full path is: `~/Library/Application Support/REAPER/Scripts`.

## File Format

The `reacoma.ini` file is a typical [ini format](https://en.wikipedia.org/wiki/INI_file). The following example demonstrates all the possible options you can use.

```ini
[reacoma]
output=source #files are output to the same location as the source
output=media # files are output to the REAPER Media folder
output=/Users/james/Documents/reacoma-output #files are output to this folder. It MUST exist.
binaries=/usr/local/bin/flucoma # a custom location for the FluCoMa CLI Binaries
```


