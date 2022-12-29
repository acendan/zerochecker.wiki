Welcome to the wiki! This is the go-to hub for information on how to install and use **zerochecker**.

## Installation
To install **zerochecker**, simply download the latest available version for your operating system from [the Releases page](https://github.com/acendan/zerochecker/releases)! Alternatively, you can go to [the Builds folder](https://github.com/acendan/zerochecker/tree/master/Builds) and download the most recently uploaded version, though it may be more bleeding-edge/work in progress. 

## Usage
**zerochecker** is a command-line utility. On Windows, you will need to run **zerochecker** from a Command Prompt or [Windows Terminal](https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701). On Mac, you'll need to use Terminal. On Linux... okay if you're using Linux you probably know how to open bash, zsh, fish, etc.

In the examples below, it is assumed that `.\zerochecker.exe` refers to the relative directory where you downloaded the version of **zerochecker** for your platform. You will need to use the fully qualified or relative path accordingly, i.e. `C:\Users\Aaron\Tools\zerochecker.exe`

```posh
.\zerochecker.exe [options] <files> <folders>

# Run zerochecker with default analysis mode (no optional parameters). Scan two different files.
.\zerochecker.exe 'C:\folder\cool_file.wav' 'C:\folder\weird_file.flac'

# Run with mono compatibility checker mode. Scans all audio files in subfolder (recursively).
.\zerochecker.exe -m 'C:\folder\subfolder\'

# Run with default analysis mode, outputting results to a .csv file. Scan one file.
.\zerochecker.exe -c 'C:\folder\output_log.csv' 'C:\folder\cool_file.wav'

# Run with default analysis mode and various optional parameters set.
.\zerochecker.exe --min=0.1 --consec=5 'C:\folder\weird_file.flac'
```

## Options
Short options like '-m' should have a space, followed by the desired value.
Long options like '--min' should have an equals sign instead. Refer to **Usage** above for examples.

```posh
-h|--help               # Prints the list of commands
-v|--version            # Prints the current version number

# Analysis Modes
# zerochecker default mode, no optional arguments required.
-m|--mono <0.9>         # Mono compatibility checker. Similarity threshold (0.0 - 1.0), where 1.0 is identical across all channels.

# Options available in ALL analysis modes (zerochecker & mono compatibiliity checker)
-c|--csv <output.csv>   # Output results to specified .csv filepath
-o|--offset <0>         # Number of samples offset from start/end
-n|--num <-1>           # Number of samples to analyze before stopping (-1 = entire file)

# Options ONLY in zerochecker/default analysis mode
-s|--consec <0>         # Number of consecutive samples past threshold to be considered a non-zero
-x|--max <1.0>          # Maximum amplitude considered for non-zeros (0.0 - 1.0)
-y|--min <0.003>        # Minimum amplitude considered for non-zeros (0.0 - 1.0)
```
 
## Analysis Modes
**zerochecker** currently features two different **analysis modes**, so refer to their respective pages in the wiki (linked below) for a thorough breakdown of what they are, why you might want to use them, and of course, how to utilize the information they provide in a practical manner:

1. [zerochecker](https://github.com/acendan/zerochecker/wiki/1.-zerochecker)
> _...allows you to locate the first and last non-zero samples in audio files. This can be used to identify leading/trailing silence or discrepencies across assets that should be tightly synchronized._

2. [mono compatibility checker](https://github.com/acendan/zerochecker/wiki/2.-mono-compatibility-checker)
> _...allows you to scan multichannel files for mono folddown compatibility, determining whether all channels contain the same content. This can be used to dramatically reduce space consumption and more accurately control spatialization of content in games._