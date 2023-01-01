Welcome to the wiki! This is the go-to hub for information on how to install and use **zerochecker**.

## Installation
To install **zerochecker**, simply download the latest available version for your operating system from [the stable Releases page](https://github.com/acendan/zerochecker/releases)! Alternatively, you can go to [the source code's Builds folder](https://github.com/acendan/zerochecker/tree/master/Builds) and download the most recently uploaded version, though it may be more bleeding-edge/work in progress. 

## Usage
**zerochecker** is a command-line utility. On Windows, you will need to run **zerochecker** from a Command Prompt or [Windows Terminal](https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701). On Mac, you'll need to use Terminal. On Linux... bash, zsh, fish, etc.

In the examples below, it is assumed that `.\zerochecker.exe` refers to the relative directory where you downloaded the version of **zerochecker** for your platform. You will need to use the fully qualified or relative path accordingly, i.e. `C:\Users\Aaron\Tools\zerochecker.exe`

```posh
.\zerochecker.exe [options] <files> <folders>

# Run zerochecker, default analysis mode. No optional parameters required. Scan two different files.
.\zerochecker.exe 'C:\folder\cool_file.wav' 'C:\folder\weird_file.flac'

# Run monochecker, mono compatibility mode [-m]. Scans all audio files in subfolder (recursively).
.\zerochecker.exe -m 'C:\folder\subfolder\'

# Run zerochecker, outputting results to a .csv file.
.\zerochecker.exe -c 'C:\folder\output_log.csv' 'C:\folder\subfolder\'

# Run zerochecker, various optional parameters set.
.\zerochecker.exe --min=0.1 --consec=5 'C:\folder\weird_file.flac'
```

In general, I strongly recommend outputting results to a .csv file with the [-c|--csv] option! Especially when working with a large number of files.

## Options
Short options like '-m' should have a space, followed by the desired value.
Long options like '--min' should have an equals sign instead. Refer to **Usage** above for examples.

```posh
-h|--help               # Prints the list of commands
-v|--version            # Prints the current version number

# Analysis Modes
                        # 1. zerochecker (default). No optional arguments required.
-m|--mono <0.9>         # 2. monochecker. Similarity threshold (0.0 - 1.0), where 1.0 is identical across all channels.

# Options available in ALL analysis modes (zerochecker & mono compatibiliity checker)
-c|--csv <output.csv>   # Output results to specified .csv filepath
-o|--offset <0>         # Number of samples offset from start/end
-n|--num <-1>           # Number of samples to analyze before stopping (-1 = entire file)

# Options ONLY in zerochecker/default analysis mode
-s|--consec <0>         # Number of consecutive samples past threshold to be considered a non-zero
-x|--max <1.0>          # Maximum amplitude considered for non-zeros (0.0 - 1.0)
-y|--min <0.003>        # Minimum amplitude considered for non-zeros (0.0 - 1.0)
```