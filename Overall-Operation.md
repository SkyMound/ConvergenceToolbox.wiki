# Introduction

On this page, we'll take a look at how the application works as a whole. Here, I'll try to make things as easy to understand as possible, so we'll use shortcuts and abstractions to make things simpler. We'll go into more detail on other pages. Also, this isn't the subject I'm most comfortable with, so please don't hesitate to correct me!

# Dynamic Code Injection

Let's dive right in. There exist many ways to mod a game like 'live memory editing', 'dll editing', ... Since, Convergence is made with Unity and we simply want to provide tools for speedrunning (that we dont always need when playing), 'Dynamic code injection' technique appears to be the most appropriate. Here are some advantages of this technique : 
- The original dll and game files are not affected, after restart the game will be cleared of all mods.
- As Unity is a well-know game engine, many Code Injector are already available.
- Those Code Injector let you inject high-level languages such as C#, as if you were building an Unity game.

With dynamic code injection, instead of directly modifying the program's files stored on the hard disk, the modifications are made in the computer's random access memory (RAM) while the program is running.
The injected code is added to the program's memory space, allowing it to alter the behavior or extend the functionality of the running program.
<p align="center"><img src="https://github.com/SkyMound/ConvergenceToolbox/assets/85561213/c721fbac-957b-4829-a9f8-ff37fa56ff66"/></p>

By **running convergence (1)**, it will create a new process in the RAM named `Convergence`. Then it will **load within the process game files (2)** needed for the game to work properly. When **running CTB (3)**, we will get a reference to the process `Convergence` and **load within our Tools using the Code Injector (4)**. Once our tools is fully loaded, it will be able to **interact with the game files (5)** by calling public functions or accessing objects in the scene, ...

# Autosplit

In order to interact with LiveSplit, we used LiveSplit.Server. It deploys a Socket Server and communicate with LiveSplit App when it receives a command from a Socket Client. From this point, we can easily interact with LS by creating a Socket Client connected to the server and sending command at the right moment.
<p align="center"><img src="https://github.com/SkyMound/ConvergenceToolbox/assets/85561213/951aef40-ecdd-4cdf-a2d8-cf6641383a68"/></p>

To better understand, let's look at an example.
Let's say the run has just started, the first split will happen after beating Janet. Note that when you beat Janet, you unlock Timewinder, so we'll rely on this to know when to split. **The Tools will cyclically check (1)** whether the player has unlocked the timewinder : `if( hero.HasTimewinderAbility == true )`. The moment it happens, the tools will **send a message to the LiveSplit Socket Server (2)**. Once LS Server receives the message, **it performs the appropriate operations (3)**.