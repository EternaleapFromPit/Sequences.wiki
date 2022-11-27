Compiled and ready to run releases could be find there:
https://github.com/EternaleapFromPit/Sequences/releases

Visual Studio 2022 used to build and test the project.
It doesn't work inside older versions of Visual Studio as net 6 is used.
SqlExpress is used to store the data. Please use create script from Database folder.
In order to run the solution app.config have to be altered inside of SequenceLibrary project.

You could run Web Api project after the build manually this way:
![image](https://user-images.githubusercontent.com/101038053/204161609-311acac0-6d93-499b-926c-fa72d29d9f5c.png)
Obviously you may use any other way.
SequenceLibrary.dll.config have to be placed inside directory (copy app.config and rename it). 


And at the same time you could run and debug the SequenceWebApiClient staying in visual studio environment.
