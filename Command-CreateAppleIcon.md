The command *`CreateAppleIcon`* lets you create a MacOS `.icns`-file from a given input `.png`-file. Internally the input `.png` gets scaled to square images of the pixel sizes 16x16, 32x32, 64x64, 128x128 and 256x256.  The resulting `.icns`-file is generated in the directory of the input file, with an `.icns` suffix.  The command line is:

    `jlgen CreateAppleIcon <input.png>`

A sample command line is

    `jlgen CreateAppleIcon felix.png`

This results in the creation of the file `felix.icns` in the same directory as `felix.png`.

