# Design plans and goals
Current plans:
* Get a basic 2D renderer
* Get a basic 3D renderer

***

The 3D renderer will have a UI library that will use instances of the 2D renderer to draw things. That will give the ability for users to take a 2D game they made and, for example, simply put it in a 3D world on a display.

***

Textures. The user will have the ability to generate and edit textures at runtime. That could create interesting design choices. For example, an algorithm for generating custom textures, random each time. It would give a different aspect and make the game feel more dynamic.
Another example for dynamic textures could be an interactive display, maybe like a terminal. You could write a terminal and use it as a means of communication with the user.

***

Scripting. Scripting will be done, for now, using IronPython. Later, if I have time, I will write a custom scripting language designed to run on top of a virtual machine designed for the engine.
Maybe some sort of a visual scripting engine later on, it could make scripting quick things easy, maybe linking a door to a button. Instead of writing a whole script for that, maybe there can be a visual system to simply like the two.

***

C++ or C#, that is the question. With Microsoft's current news, the .Net CLR is getting ported over to Mac OS X, Unixoids and so on. Currently, the game engine runs on Mono perfectly, but I don't feel it's quite as fast as having a native engine. Though writing native code that works on three platforms is a challenge.