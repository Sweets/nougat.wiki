# General Usage

Nougat at least have one backend and its dependencies supplied to run. You also need to export the screenshot directory for Nougat to save screenshots to.

You must export the `NOUGAT_SCREENSHOT_DIRECTORY` in either an rc file for your desired shell, or a profile file before using Nougat.

```
export NOUGAT_SCREENSHOT_DIRECTORY="$HOME/Screenshots"
```

While it doesn't break anything, it's recommended that you don't leave a trailing slash in the screenshot directory.
The following command-line options, as well as any combination of them, can be used to take a screenshot.

# Command-line options

|Options|Functionality|
|-|-|
|-h|The general help command for Nougat.|
|-f|Takes a fullscreen screenshot.|
|-s|Does not output the file's path.|
|-u|Hides the cursor. (maim backend only)|
|-t|Places the screenshot in `/tmp` rather than the set directory.|
|-c|Copies to the image to the clipboard.|
|-b [maim\|scrot\|imagemagick]|Specifies which backend should be used when taking a screenshot.|
|-S|Selects images based on a user-specified string.* (this will likely be removed in the next Nougat update.)|
|-p|Cleans symlinks that point to nowhere in the `all` subdirectory.*|

\* Does not take a screenshot.

# Troubleshooting

### I've just installed Nougat, and set it to a keybinding, but it doesn't work with the keybinding.

First ensure that you meet the dependencies of at least one backend. If you've exported the screenshot directory, you will be required to logout and log back in.

### Nougat always outputs the path of a screenshot.

This is done to make it easier to integrate Nougat into other applications (for example an image uploader).

Pass `-s`.

### My name is Ted

Get the developer and three general Linux users of varying experience levels together for an hour in a Discord voice chat, one explaining a handful of commands to install it, the other two making a pacman package for you. Then, one puts the package on the AUR, and install from there.