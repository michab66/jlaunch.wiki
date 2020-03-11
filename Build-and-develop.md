## Preconditions
* Requires Microsoft Visual Studio.  Version 19 was used for the implementation.
* Requires a JLink-generated, ready-rolled Java application image.  That is, you need to have a module name and the name of the main class at hand.

## Project config
* For debugging, set the location of the jvm.dll to use.  This is typically the jvm.dll inside your JLink-generated application image.
* For debugging [disable stop on 0xc0000005 Illegal access](https://stackoverflow.com/questions/36250235/exception-0xc0000005-from-jni-createjavavm-jvm-dll).  The Java VM performs deliberate null pointer accesses on startup.
* Make sure the environment variable `JAVA_HOME` is defined since it is used by the project to refer to includes and libraries.
