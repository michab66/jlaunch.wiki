The jlaunch project offers a simple command line executable `jlgen`.  Invoking `jlgen` without any parameters on the command line prints the list of supported commands.  The following functionality is currently supported:

* Create a jigsaw compatible Windows executable that can launch a jlink-generated application image. (Command [MakeLauncher](https://github.com/michab66/jlaunch/wiki/Command-MakeLauncher))
* Create a Windows .ico file from a single .png file. (Command [CreateWindowsIcon](https://github.com/michab66/jlaunch/wiki/Command-CreateWindowsIcon))
* Create a MacOS .icns file from a single .png file.  (Command [CreateAppleIcon](https://github.com/michab66/jlaunch/wiki/Command-CreateAppleIcon)) Note that this is done on Windows.

`jlgen` is a Windows executable, its latest release is can be downloaded under [project releases](https://github.com/michab66/jlaunch/releases).  The software consists of a single, self-contained executable, no installation is required.

Invoking `jlgen` without any parameters on the command line prints the list of supported commands.
