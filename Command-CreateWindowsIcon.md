The command *`CreateWindowsIcon`* lets you create a Windows `.ico`-file from a given input `.png`-file. Internally the input `.png` gets scaled to square images of the pixel sizes 16x16, 32x32, 64x64, 128x128 and 256x256.  The resulting `.ico`-file is generated in the directory of the input file, with an `.ico` suffix.  The command line is:

    `jlgen CreateWindowsIcon <input.png>`.

A sample command line is

    `jlgen CreateWindowsIcon felix.png`.

This results in the creation of the file `felix.ico` in the same directory as `felix.png`.