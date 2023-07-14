# Introduction

On this page, we'll take a look at how the application works as a whole. Here, I'll try to make things as easy to understand as possible, so we'll use shortcuts and abstractions to make things simpler. We'll go into more detail on other pages. Also, this isn't the subject I'm most comfortable with, so please don't hesitate to correct me!

# Dynamic Code Injection

Let's dive right in. There exist many ways to mod a game like 'live memory editing', 'dll editing', ... Since, Convergence is made with Unity and we simply want to provide tools for speedrunning (that we dont always need when playing), 'Dynamic code injection' technique appears to be the most suitable. Here's some advantages of using this technique : 
- The original dll and game files are not affected, after restart the game will be cleared of all mods.
- As Unity is a well-know game engine, many Code Injector are already available.
- Those Code Injector let you inject high-level languages such as C#, as if you were building an Unity game.

With dynamic code injection, instead of directly modifying the program's files stored on the hard disk, the modifications are made in the computer's random access memory (RAM) while the program is running.
The injected code is added to the program's memory space, allowing it to alter the behavior or extend the functionality of the running program.